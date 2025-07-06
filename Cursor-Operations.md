# Cursor Operations

Master efficient data iteration with async cursors in React IndexedDB AsyncAPI. Learn advanced patterns for processing large datasets with minimal memory usage.

## Understanding Cursors

Cursors provide a way to iterate through records one at a time, making them perfect for:
- Processing large datasets without loading everything into memory
- Implementing pagination
- Performing streaming operations
- Building search functionality

### Basic Cursor Usage

```typescript
const store = dbAPI.query('users', 'readonly');

// Open a cursor to iterate through all records
const cursor = await store.openCursor();

for await (const record of cursor) {
  console.log('Key:', record.key);
  console.log('Value:', record.value);
  console.log('Primary Key:', record.primaryKey);
}
```

### Cursor with Key Range

```typescript
// Iterate through records with IDs between 100 and 200
const cursor = await store.openCursor(
  IDBKeyRange.bound(100, 200)
);

for await (const record of cursor) {
  console.log(`User ${record.key}:`, record.value.name);
}
```

### Cursor Direction

```typescript
// Iterate in reverse order (newest first)
const reverseCursor = await store.openCursor(
  undefined, // No key range
  'prev'     // Previous direction
);

for await (const record of reverseCursor) {
  console.log('Recent user:', record.value);
}

// Available directions:
// 'next' (default) - forward order
// 'nextunique' - forward, unique keys only
// 'prev' - reverse order
// 'prevunique' - reverse, unique keys only
```

## Index Cursors

### Basic Index Iteration

```typescript
// Iterate through users by email index
const emailCursor = await store.index('email').openCursor();

for await (const record of emailCursor) {
  console.log(`Email: ${record.key}, User: ${record.value.name}`);
}

// Iterate through users in a specific age range
const ageCursor = await store.index('age').openCursor(
  IDBKeyRange.bound(25, 35) // Ages 25-35
);

for await (const record of ageCursor) {
  console.log(`Age ${record.key}: ${record.value.name}`);
}
```

### Key-Only Cursors

When you only need keys (more efficient):

```typescript
// Get all user IDs without loading full user objects
const keyCursor = await store.openKeyCursor();

const userIds = [];
for await (const record of keyCursor) {
  userIds.push(record.key);
}

console.log('All user IDs:', userIds);

// Get all emails without loading full user objects
const emailKeyCursor = await store.index('email').openKeyCursor();

const emails = [];
for await (const record of emailKeyCursor) {
  emails.push(record.key);
}

console.log('All emails:', emails);
```

## Advanced Cursor Patterns

### Pagination with Cursors

```typescript
class CursorPaginator<T> {
  constructor(
    private store: any,
    private indexName?: string,
    private keyRange?: IDBKeyRange,
    private direction: IDBCursorDirection = 'next'
  ) {}

  async getPage(pageSize: number, startKey?: IDBValidKey): Promise<{
    data: T[];
    nextKey?: IDBValidKey;
    hasMore: boolean;
    totalProcessed: number;
  }> {
    const source = this.indexName ? this.store.index(this.indexName) : this.store;
    const cursor = await source.openCursor(this.keyRange, this.direction);
    
    const data: T[] = [];
    let nextKey: IDBValidKey | undefined;
    let hasMore = false;
    let totalProcessed = 0;

    // Skip to start position if continuing from previous page
    if (startKey !== undefined) {
      for await (const record of cursor) {
        totalProcessed++;
        if (this.compareKeys(record.key, startKey) >= 0) {
          break;
        }
      }
    }

    // Collect page data
    let collected = 0;
    for await (const record of cursor) {
      if (collected >= pageSize) {
        nextKey = record.key;
        hasMore = true;
        break;
      }
      
      data.push(record.value);
      collected++;
      totalProcessed++;
    }

    return { data, nextKey, hasMore, totalProcessed };
  }

  private compareKeys(a: IDBValidKey, b: IDBValidKey): number {
    if (a < b) return -1;
    if (a > b) return 1;
    return 0;
  }
}

// Usage
const paginator = new CursorPaginator<User>(
  dbAPI.query('users', 'readonly'),
  'createdAt', // Sort by creation date
  IDBKeyRange.lowerBound(new Date('2024-01-01')), // From 2024 onwards
  'prev' // Newest first
);

// Get first page
const page1 = await paginator.getPage(20);
console.log('Page 1 users:', page1.data);

// Get second page
const page2 = await paginator.getPage(20, page1.nextKey);
console.log('Page 2 users:', page2.data);
```

### Search with Cursors

```typescript
class CursorSearch<T> {
  constructor(private store: any) {}

  async search(
    predicate: (item: T) => boolean,
    options: {
      limit?: number;
      indexName?: string;
      keyRange?: IDBKeyRange;
      direction?: IDBCursorDirection;
    } = {}
  ): Promise<T[]> {
    const { limit = Infinity, indexName, keyRange, direction = 'next' } = options;
    
    const source = indexName ? this.store.index(indexName) : this.store;
    const cursor = await source.openCursor(keyRange, direction);
    
    const results: T[] = [];
    
    for await (const record of cursor) {
      if (predicate(record.value)) {
        results.push(record.value);
        
        if (results.length >= limit) {
          break;
        }
      }
    }
    
    return results;
  }

  async searchText(
    fields: (keyof T)[],
    searchTerm: string,
    options: {
      caseSensitive?: boolean;
      limit?: number;
      indexName?: string;
    } = {}
  ): Promise<T[]> {
    const { caseSensitive = false, limit = 50, indexName } = options;
    const searchValue = caseSensitive ? searchTerm : searchTerm.toLowerCase();

    return this.search(
      (item: T) => {
        return fields.some(field => {
          const value = item[field];
          if (typeof value === 'string') {
            const searchIn = caseSensitive ? value : value.toLowerCase();
            return searchIn.includes(searchValue);
          }
          return false;
        });
      },
      { limit, indexName }
    );
  }

  async searchRange<K extends keyof T>(
    field: K,
    min: T[K],
    max: T[K],
    options: { limit?: number } = {}
  ): Promise<T[]> {
    const { limit = Infinity } = options;

    return this.search(
      (item: T) => {
        const value = item[field];
        return value >= min && value <= max;
      },
      { limit }
    );
  }
}

// Usage
const searcher = new CursorSearch<User>(dbAPI.query('users', 'readonly'));

// Text search across multiple fields
const johnUsers = await searcher.searchText(
  ['name', 'email'], 
  'john',
  { caseSensitive: false, limit: 10 }
);

// Age range search
const youngUsers = await searcher.searchRange(
  'age', 
  18, 
  30,
  { limit: 100 }
);

// Custom search
const activeAdmins = await searcher.search(
  user => user.isActive && user.role === 'admin',
  { limit: 50 }
);
```

### Streaming Data Processing

```typescript
class StreamProcessor<T> {
  constructor(private store: any) {}

  async processStream(
    processor: (item: T, index: number) => Promise<void> | void,
    options: {
      batchSize?: number;
      indexName?: string;
      keyRange?: IDBKeyRange;
      direction?: IDBCursorDirection;
      onProgress?: (processed: number, batch: T[]) => void;
    } = {}
  ): Promise<{ processed: number; duration: number }> {
    const { 
      batchSize = 1, 
      indexName, 
      keyRange, 
      direction = 'next',
      onProgress 
    } = options;
    
    const startTime = performance.now();
    const source = indexName ? this.store.index(indexName) : this.store;
    const cursor = await source.openCursor(keyRange, direction);
    
    let processed = 0;
    let batch: T[] = [];

    for await (const record of cursor) {
      batch.push(record.value);
      
      if (batch.length >= batchSize) {
        // Process batch
        await Promise.all(
          batch.map((item, index) => processor(item, processed + index))
        );
        
        processed += batch.length;
        
        if (onProgress) {
          onProgress(processed, [...batch]);
        }
        
        batch = [];
        
        // Yield control to prevent UI blocking
        await new Promise(resolve => setTimeout(resolve, 0));
      }
    }

    // Process remaining items
    if (batch.length > 0) {
      await Promise.all(
        batch.map((item, index) => processor(item, processed + index))
      );
      processed += batch.length;
      
      if (onProgress) {
        onProgress(processed, batch);
      }
    }

    const duration = performance.now() - startTime;
    return { processed, duration };
  }

  async map<R>(
    mapper: (item: T, index: number) => R | Promise<R>,
    options: {
      batchSize?: number;
      indexName?: string;
      keyRange?: IDBKeyRange;
    } = {}
  ): Promise<R[]> {
    const results: R[] = [];
    
    await this.processStream(
      async (item, index) => {
        const result = await mapper(item, index);
        results.push(result);
      },
      options
    );
    
    return results;
  }

  async filter(
    predicate: (item: T, index: number) => boolean | Promise<boolean>,
    options: {
      limit?: number;
      batchSize?: number;
      indexName?: string;
      keyRange?: IDBKeyRange;
    } = {}
  ): Promise<T[]> {
    const { limit = Infinity } = options;
    const results: T[] = [];
    
    await this.processStream(
      async (item, index) => {
        if (results.length >= limit) return;
        
        if (await predicate(item, index)) {
          results.push(item);
        }
      },
      options
    );
    
    return results;
  }

  async reduce<R>(
    reducer: (accumulator: R, item: T, index: number) => R | Promise<R>,
    initialValue: R,
    options: {
      batchSize?: number;
      indexName?: string;
      keyRange?: IDBKeyRange;
    } = {}
  ): Promise<R> {
    let accumulator = initialValue;
    
    await this.processStream(
      async (item, index) => {
        accumulator = await reducer(accumulator, item, index);
      },
      options
    );
    
    return accumulator;
  }
}

// Usage examples
const processor = new StreamProcessor<User>(dbAPI.query('users', 'readonly'));

// Process large dataset without memory issues
const stats = await processor.processStream(
  async (user, index) => {
    await updateUserStatistics(user);
    console.log(`Processed user ${index + 1}: ${user.name}`);
  },
  {
    batchSize: 100,
    onProgress: (processed, batch) => {
      console.log(`Progress: ${processed} users processed`);
    }
  }
);

// Map users to emails
const emails = await processor.map(
  user => user.email,
  { batchSize: 500 }
);

// Filter active users
const activeUsers = await processor.filter(
  user => user.isActive,
  { limit: 1000, batchSize: 100 }
);

// Calculate total age
const totalAge = await processor.reduce(
  (sum, user) => sum + user.age,
  0,
  { batchSize: 1000 }
);
```

## Aggregation with Cursors

### Group By Operations

```typescript
class CursorAggregator<T> {
  constructor(private store: any) {}

  async groupBy<K extends keyof T>(
    field: K,
    options: {
      indexName?: string;
      keyRange?: IDBKeyRange;
      countOnly?: boolean;
    } = {}
  ): Promise<Map<T[K], T[] | number>> {
    const { indexName, keyRange, countOnly = false } = options;
    const source = indexName ? this.store.index(indexName) : this.store;
    const cursor = await source.openCursor(keyRange);
    
    const groups = new Map<T[K], T[] | number>();
    
    for await (const record of cursor) {
      const item = record.value as T;
      const key = item[field];
      
      if (countOnly) {
        groups.set(key, ((groups.get(key) as number) || 0) + 1);
      } else {
        if (!groups.has(key)) {
          groups.set(key, []);
        }
        (groups.get(key) as T[]).push(item);
      }
    }
    
    return groups;
  }

  async aggregate<K extends keyof T, V extends keyof T>(
    groupField: K,
    valueField: V,
    aggregateFunc: (values: T[V][]) => number,
    options: {
      indexName?: string;
      keyRange?: IDBKeyRange;
    } = {}
  ): Promise<Map<T[K], number>> {
    const { indexName, keyRange } = options;
    const source = indexName ? this.store.index(indexName) : this.store;
    const cursor = await source.openCursor(keyRange);
    
    const groups = new Map<T[K], T[V][]>();
    
    for await (const record of cursor) {
      const item = record.value as T;
      const groupKey = item[groupField];
      const value = item[valueField];
      
      if (!groups.has(groupKey)) {
        groups.set(groupKey, []);
      }
      groups.get(groupKey)!.push(value);
    }
    
    const result = new Map<T[K], number>();
    for (const [key, values] of groups) {
      result.set(key, aggregateFunc(values));
    }
    
    return result;
  }

  async statistics<K extends keyof T>(
    field: K,
    options: {
      indexName?: string;
      keyRange?: IDBKeyRange;
    } = {}
  ): Promise<{
    count: number;
    sum: number;
    average: number;
    min: T[K];
    max: T[K];
    median: T[K];
  } | null> {
    const { indexName, keyRange } = options;
    const source = indexName ? this.store.index(indexName) : this.store;
    const cursor = await source.openCursor(keyRange);
    
    const values: T[K][] = [];
    
    for await (const record of cursor) {
      const value = (record.value as T)[field];
      if (typeof value === 'number') {
        values.push(value);
      }
    }
    
    if (values.length === 0) return null;
    
    const numValues = values as number[];
    const sorted = [...numValues].sort((a, b) => a - b);
    const sum = numValues.reduce((a, b) => a + b, 0);
    
    return {
      count: values.length,
      sum,
      average: sum / values.length,
      min: sorted[0] as T[K],
      max: sorted[sorted.length - 1] as T[K],
      median: sorted[Math.floor(sorted.length / 2)] as T[K]
    };
  }
}

// Usage
const aggregator = new CursorAggregator<User>(dbAPI.query('users', 'readonly'));

// Count users by role
const usersByRole = await aggregator.groupBy('role', { countOnly: true });
console.log('Users by role:', Object.fromEntries(usersByRole));

// Group users by department
const usersByDept = await aggregator.groupBy('department');
console.log('Users by department:', usersByDept);

// Average age by department
const avgAgeByDept = await aggregator.aggregate(
  'department',
  'age',
  ages => ages.reduce((sum, age) => sum + age, 0) / ages.length
);

// User age statistics
const ageStats = await aggregator.statistics('age');
console.log('Age statistics:', ageStats);
```

## Cursor Performance Tips

### Efficient Key Range Usage

```typescript
// ✅ Good: Use key ranges to limit cursor scope
const recentUsers = await store.index('createdAt').openCursor(
  IDBKeyRange.lowerBound(new Date('2024-01-01'))
);

// ❌ Bad: Iterate all records and filter in code
const allUsersCursor = await store.openCursor();
const recentUsers2 = [];
for await (const record of allUsersCursor) {
  if (record.value.createdAt >= new Date('2024-01-01')) {
    recentUsers2.push(record.value);
  }
}
```

### Early Termination

```typescript
// Stop iteration when you have enough results
const findActiveUsers = async (limit: number) => {
  const cursor = await store.index('isActive').openCursor(true); // true = active
  const results = [];
  
  for await (const record of cursor) {
    results.push(record.value);
    
    if (results.length >= limit) {
      break; // Stop iteration early
    }
  }
  
  return results;
};
```

### Memory-Conscious Processing

```typescript
// Process data in chunks to avoid memory buildup
const processLargeDataset = async () => {
  const cursor = await store.openCursor();
  const CHUNK_SIZE = 1000;
  let chunk = [];
  
  for await (const record of cursor) {
    chunk.push(record.value);
    
    if (chunk.length >= CHUNK_SIZE) {
      await processChunk(chunk);
      chunk = []; // Clear chunk to free memory
      
      // Yield control to prevent UI blocking
      await new Promise(resolve => setTimeout(resolve, 0));
    }
  }
  
  // Process remaining items
  if (chunk.length > 0) {
    await processChunk(chunk);
  }
};
```

## Real-World Examples

### Data Export with Progress

```typescript
const exportDataWithProgress = async (
  onProgress: (current: number, total: number) => void
) => {
  // First, count total records
  const store = dbAPI.query('users', 'readonly');
  const total = await store.count();
  
  const cursor = await store.openCursor();
  const results = [];
  let processed = 0;
  
  for await (const record of cursor) {
    results.push(record.value);
    processed++;
    
    // Report progress every 100 records
    if (processed % 100 === 0) {
      onProgress(processed, total);
    }
  }
  
  onProgress(total, total); // Final progress update
  return results;
};
```

### Building Search Indexes

```typescript
const buildSearchIndex = async () => {
  const cursor = await store.openCursor();
  const searchIndex = new Map<string, number[]>();
  
  for await (const record of cursor) {
    const user = record.value;
    const searchableText = `${user.name} ${user.email} ${user.department}`.toLowerCase();
    
    // Extract searchable terms
    const terms = searchableText.split(/\s+/).filter(term => term.length > 2);
    
    for (const term of terms) {
      if (!searchIndex.has(term)) {
        searchIndex.set(term, []);
      }
      searchIndex.get(term)!.push(user.id);
    }
  }
  
  // Store search index
  const indexStore = dbAPI.query('searchIndex');
  for (const [term, userIds] of searchIndex) {
    await indexStore.put({ term, userIds });
  }
};
```

Cursor operations are essential for building efficient, scalable applications with IndexedDB. They provide the foundation for processing large datasets, implementing search functionality, and building responsive user interfaces.

For more advanced patterns, see:
- [Performance Optimization](Performance-Optimization) for scaling techniques
- [Complete Examples](Complete-Examples) for real-world implementations
- [API Reference](API-Reference) for detailed cursor API documentation
