# Performance Optimization

Advanced techniques for optimizing performance when using React IndexedDB AsyncAPI. Learn how to handle large datasets, optimize queries, and improve user experience.

## Query Optimization

### Use Indexes Effectively

Indexes are crucial for fast queries. Design your schema with query patterns in mind:

```typescript
const optimizedSchema = (db: IDBDatabase) => {
  if (!db.objectStoreNames.contains('products')) {
    const productStore = db.createObjectStore('products', { keyPath: 'id', autoIncrement: true });
    
    // Index frequently queried fields
    productStore.createIndex('category', 'category');           // Filter by category
    productStore.createIndex('price', 'price');                 // Price range queries
    productStore.createIndex('isActive', 'isActive');           // Active/inactive filter
    productStore.createIndex('createdAt', 'createdAt');         // Date-based queries
    
    // Compound indexes for complex queries
    productStore.createIndex('categoryPrice', ['category', 'price']);
    productStore.createIndex('activeCategory', ['isActive', 'category']);
  }
};

// Efficient query using compound index
const getActiveProductsByCategory = async (category: string) => {
  const store = dbAPI.query('products', 'readonly');
  return await store.index('activeCategory').getAll([true, category]);
};

// Efficient price range query
const getProductsInPriceRange = async (minPrice: number, maxPrice: number) => {
  const store = dbAPI.query('products', 'readonly');
  return await store.index('price').getAll(
    IDBKeyRange.bound(minPrice, maxPrice)
  );
};
```

### Optimize Key Range Queries

Use specific key ranges instead of filtering in JavaScript:

```typescript
// ❌ Inefficient - gets all data then filters
const getRecentProducts = async () => {
  const store = dbAPI.query('products', 'readonly');
  const allProducts = await store.getAll();
  const oneWeekAgo = new Date(Date.now() - 7 * 24 * 60 * 60 * 1000);
  return allProducts.filter(product => product.createdAt > oneWeekAgo);
};

// ✅ Efficient - uses index with key range
const getRecentProductsOptimized = async () => {
  const store = dbAPI.query('products', 'readonly');
  const oneWeekAgo = new Date(Date.now() - 7 * 24 * 60 * 60 * 1000);
  return await store.index('createdAt').getAll(
    IDBKeyRange.lowerBound(oneWeekAgo)
  );
};

// Multiple specific values using multiple queries
const getProductsByCategories = async (categories: string[]) => {
  const store = dbAPI.query('products', 'readonly');
  const results = await Promise.all(
    categories.map(category => 
      store.index('category').getAll(category)
    )
  );
  return results.flat();
};
```

### Limit Result Sets

Always limit queries when possible to reduce memory usage:

```typescript
// Pagination helper
class PaginatedQuery<T> {
  constructor(
    private store: any,
    private indexName?: string,
    private keyRange?: IDBKeyRange
  ) {}

  async getPage(pageSize: number, startKey?: IDBValidKey): Promise<{
    data: T[];
    nextKey?: IDBValidKey;
    hasMore: boolean;
  }> {
    const index = this.indexName ? this.store.index(this.indexName) : this.store;
    const cursor = await index.openCursor(this.keyRange);
    
    const data: T[] = [];
    let nextKey: IDBValidKey | undefined;
    let hasMore = false;

    // Skip to start key if provided
    if (startKey) {
      let found = false;
      for await (const record of cursor) {
        if (record.key >= startKey) {
          found = true;
          break;
        }
      }
      if (!found) return { data: [], hasMore: false };
    }

    // Collect page data
    let count = 0;
    for await (const record of cursor) {
      if (count >= pageSize) {
        nextKey = record.key;
        hasMore = true;
        break;
      }
      data.push(record.value);
      count++;
    }

    return { data, nextKey, hasMore };
  }
}

// Usage
const paginatedProducts = new PaginatedQuery(
  dbAPI.query('products', 'readonly'),
  'createdAt',
  IDBKeyRange.lowerBound(new Date('2024-01-01'))
);

const firstPage = await paginatedProducts.getPage(20);
const secondPage = await paginatedProducts.getPage(20, firstPage.nextKey);
```

## Memory Management

### Use Cursors for Large Datasets

Cursors process data one record at a time, keeping memory usage low:

```typescript
// ❌ Memory intensive - loads all data at once
const processAllProductsBad = async () => {
  const store = dbAPI.query('products', 'readonly');
  const allProducts = await store.getAll(); // Could be millions of records
  
  allProducts.forEach(product => {
    processProduct(product);
  });
};

// ✅ Memory efficient - processes one record at a time
const processAllProductsGood = async () => {
  const store = dbAPI.query('products', 'readonly');
  const cursor = await store.openCursor();
  
  for await (const record of cursor) {
    processProduct(record.value);
    // Only current record is in memory
  }
};

// Batch processing with controlled memory usage
const batchProcessProducts = async (batchSize = 100) => {
  const store = dbAPI.query('products', 'readonly');
  const cursor = await store.openCursor();
  
  let batch = [];
  for await (const record of cursor) {
    batch.push(record.value);
    
    if (batch.length >= batchSize) {
      await processBatch(batch);
      batch = []; // Clear batch to free memory
    }
  }
  
  // Process remaining items
  if (batch.length > 0) {
    await processBatch(batch);
  }
};
```

### Implement Smart Caching

Cache frequently accessed data in memory with proper invalidation:

```typescript
class SmartCache<T> {
  private cache = new Map<string, { data: T; timestamp: number; ttl: number }>();
  private readonly defaultTTL = 5 * 60 * 1000; // 5 minutes

  set(key: string, data: T, ttl = this.defaultTTL): void {
    this.cache.set(key, {
      data,
      timestamp: Date.now(),
      ttl
    });
  }

  get(key: string): T | null {
    const cached = this.cache.get(key);
    if (!cached) return null;

    if (Date.now() - cached.timestamp > cached.ttl) {
      this.cache.delete(key);
      return null;
    }

    return cached.data;
  }

  invalidate(key: string): void {
    this.cache.delete(key);
  }

  clear(): void {
    this.cache.clear();
  }

  // Clean expired entries
  cleanup(): void {
    const now = Date.now();
    for (const [key, cached] of this.cache.entries()) {
      if (now - cached.timestamp > cached.ttl) {
        this.cache.delete(key);
      }
    }
  }
}

// Usage with database operations
class CachedProductService {
  private cache = new SmartCache<Product[]>();

  async getProductsByCategory(category: string): Promise<Product[]> {
    const cacheKey = `products_${category}`;
    
    // Try cache first
    const cached = this.cache.get(cacheKey);
    if (cached) return cached;

    // Fetch from database
    const store = dbAPI.query('products', 'readonly');
    const products = await store.index('category').getAll(category);
    
    // Cache the result
    this.cache.set(cacheKey, products);
    
    return products;
  }

  async addProduct(product: Omit<Product, 'id'>): Promise<number> {
    const store = dbAPI.query('products');
    const id = await store.add(product);
    
    // Invalidate related cache entries
    this.cache.invalidate(`products_${product.category}`);
    
    return id;
  }
}
```

## Transaction Optimization

### Batch Operations

Group related operations into single transactions:

```typescript
// ❌ Multiple transactions - slow
const addProductsSlowly = async (products: Product[]) => {
  for (const product of products) {
    const store = dbAPI.query('products');
    await store.add(product);
  }
};

// ✅ Single transaction - fast
const addProductsFast = async (products: Product[]) => {
  const store = dbAPI.query('products');
  await Promise.all(
    products.map(product => store.add(product))
  );
};

// Chunked batch processing for very large datasets
const addProductsChunked = async (products: Product[], chunkSize = 1000) => {
  for (let i = 0; i < products.length; i += chunkSize) {
    const chunk = products.slice(i, i + chunkSize);
    const store = dbAPI.query('products');
    
    await Promise.all(
      chunk.map(product => store.add(product))
    );
    
    // Small delay to prevent UI blocking
    await new Promise(resolve => setTimeout(resolve, 0));
  }
};
```

### Read-Only Transactions

Use read-only transactions for better performance:

```typescript
// Read operations should use readonly mode
const getProductStatistics = async () => {
  const store = dbAPI.query('products', 'readonly'); // Explicit readonly
  
  const [total, active, categories] = await Promise.all([
    store.count(),
    store.index('isActive').count(true),
    getUniqueCategories(store)
  ]);

  return { total, active, categories };
};

const getUniqueCategories = async (store: any): Promise<string[]> => {
  const cursor = await store.index('category').openKeyCursor();
  const categories = new Set<string>();
  
  for await (const record of cursor) {
    categories.add(record.key as string);
  }
  
  return Array.from(categories);
};
```

## Data Structure Optimization

### Optimize Object Structure

Store data in efficient formats:

```typescript
// ❌ Inefficient structure
interface ProductBad {
  id: number;
  name: string;
  description: string;
  metadata: {
    tags: string[];
    dimensions: { width: number; height: number; depth: number; };
    specifications: Record<string, any>;
    images: { url: string; alt: string; thumbnail: string; }[];
  };
}

// ✅ Optimized structure - flatten frequently accessed fields
interface ProductGood {
  id: number;
  name: string;
  description: string;
  
  // Frequently accessed fields at top level
  price: number;
  category: string;
  isActive: boolean;
  createdAt: Date;
  
  // Less frequently accessed data can be nested
  metadata?: {
    tags?: string[];
    specifications?: Record<string, any>;
  };
  
  // Store large data separately if needed
  imageIds?: number[]; // Reference to separate images store
}

// Separate store for large binary data
interface ProductImage {
  id: number;
  productId: number;
  url: string;
  alt: string;
  thumbnail: string;
  data?: Blob; // Optional binary data
}
```

### Normalize Related Data

For complex relationships, consider normalization:

```typescript
// Instead of duplicating category data in each product
interface ProductNormalized {
  id: number;
  name: string;
  categoryId: number; // Reference to categories store
  price: number;
}

interface Category {
  id: number;
  name: string;
  description: string;
  parentId?: number;
}

// Helper to get products with category info
const getProductsWithCategories = async (): Promise<Array<ProductNormalized & { category: Category }>> => {
  const [productStore, categoryStore] = [
    dbAPI.query('products', 'readonly'),
    dbAPI.query('categories', 'readonly')
  ];

  const [products, categories] = await Promise.all([
    productStore.getAll(),
    categoryStore.getAll()
  ]);

  const categoryMap = new Map(categories.map(cat => [cat.id, cat]));

  return products.map(product => ({
    ...product,
    category: categoryMap.get(product.categoryId)!
  }));
};
```

## Background Processing

### Web Workers for Heavy Operations

Offload intensive operations to Web Workers:

```typescript
// worker.ts
import IndexedDBAsyncAPI from 'react-indexeddb-asyncapi';

self.onmessage = async (event) => {
  const { type, data } = event.data;

  try {
    switch (type) {
      case 'PROCESS_LARGE_DATASET':
        await processLargeDataset(data);
        break;
      case 'CALCULATE_STATISTICS':
        const stats = await calculateStatistics();
        self.postMessage({ type: 'STATISTICS_RESULT', data: stats });
        break;
    }
  } catch (error) {
    self.postMessage({ type: 'ERROR', error: error.message });
  }
};

const processLargeDataset = async (dataset: any[]) => {
  const dbAPI = new IndexedDBAsyncAPI('worker-db', schema, 1);
  await dbAPI.open();

  const store = dbAPI.query('processedData');
  
  for (let i = 0; i < dataset.length; i++) {
    const processed = await processItem(dataset[i]);
    await store.add(processed);
    
    // Report progress
    if (i % 100 === 0) {
      self.postMessage({ 
        type: 'PROGRESS', 
        data: { processed: i, total: dataset.length } 
      });
    }
  }
  
  self.postMessage({ type: 'PROCESSING_COMPLETE' });
};
```

```typescript
// main.ts
class BackgroundProcessor {
  private worker: Worker;

  constructor() {
    this.worker = new Worker('/worker.js');
    this.worker.onmessage = this.handleWorkerMessage.bind(this);
  }

  private handleWorkerMessage(event: MessageEvent) {
    const { type, data, error } = event.data;

    switch (type) {
      case 'PROGRESS':
        this.updateProgress(data.processed, data.total);
        break;
      case 'PROCESSING_COMPLETE':
        this.onProcessingComplete();
        break;
      case 'ERROR':
        console.error('Worker error:', error);
        break;
    }
  }

  processLargeDataset(dataset: any[]) {
    this.worker.postMessage({ type: 'PROCESS_LARGE_DATASET', data: dataset });
  }

  private updateProgress(processed: number, total: number) {
    const percentage = (processed / total) * 100;
    console.log(`Processing: ${percentage.toFixed(1)}%`);
  }

  private onProcessingComplete() {
    console.log('Processing completed!');
  }
}
```

### Debounce Frequent Operations

Prevent excessive database operations:

```typescript
class DebouncedOperations {
  private searchDebounce: number | null = null;
  private saveDebounce: number | null = null;

  debouncedSearch(query: string, callback: (results: any[]) => void, delay = 300) {
    if (this.searchDebounce) {
      clearTimeout(this.searchDebounce);
    }

    this.searchDebounce = window.setTimeout(async () => {
      const results = await this.performSearch(query);
      callback(results);
    }, delay);
  }

  debouncedSave(data: any, delay = 1000) {
    if (this.saveDebounce) {
      clearTimeout(this.saveDebounce);
    }

    this.saveDebounce = window.setTimeout(async () => {
      await this.saveData(data);
    }, delay);
  }

  private async performSearch(query: string): Promise<any[]> {
    const store = dbAPI.query('products', 'readonly');
    // Implement search logic
    return [];
  }

  private async saveData(data: any): Promise<void> {
    const store = dbAPI.query('drafts');
    await store.put(data);
  }
}
```

## Performance Monitoring

### Track Operation Performance

Monitor database operation performance:

```typescript
class PerformanceTracker {
  private metrics = new Map<string, number[]>();

  async measureOperation<T>(
    operationName: string,
    operation: () => Promise<T>
  ): Promise<T> {
    const startTime = performance.now();
    
    try {
      const result = await operation();
      const duration = performance.now() - startTime;
      
      this.recordMetric(operationName, duration);
      
      if (duration > 1000) { // Log slow operations
        console.warn(`Slow operation: ${operationName} took ${duration.toFixed(2)}ms`);
      }
      
      return result;
    } catch (error) {
      const duration = performance.now() - startTime;
      console.error(`Failed operation: ${operationName} failed after ${duration.toFixed(2)}ms`, error);
      throw error;
    }
  }

  private recordMetric(operationName: string, duration: number) {
    if (!this.metrics.has(operationName)) {
      this.metrics.set(operationName, []);
    }
    
    const metrics = this.metrics.get(operationName)!;
    metrics.push(duration);
    
    // Keep only last 100 measurements
    if (metrics.length > 100) {
      metrics.shift();
    }
  }

  getMetrics(operationName: string) {
    const metrics = this.metrics.get(operationName) || [];
    if (metrics.length === 0) return null;

    const sorted = [...metrics].sort((a, b) => a - b);
    return {
      count: metrics.length,
      average: metrics.reduce((sum, val) => sum + val, 0) / metrics.length,
      median: sorted[Math.floor(sorted.length / 2)],
      p95: sorted[Math.floor(sorted.length * 0.95)],
      min: sorted[0],
      max: sorted[sorted.length - 1]
    };
  }

  getAllMetrics() {
    const result: Record<string, any> = {};
    for (const [operation, _] of this.metrics) {
      result[operation] = this.getMetrics(operation);
    }
    return result;
  }
}

// Usage
const tracker = new PerformanceTracker();

const products = await tracker.measureOperation('getProducts', async () => {
  const store = dbAPI.query('products', 'readonly');
  return await store.getAll();
});

// View performance metrics
console.log(tracker.getAllMetrics());
```

### Monitor Storage Usage

Track storage usage to prevent quota issues:

```typescript
class StorageMonitor {
  async getStorageInfo() {
    if ('storage' in navigator && 'estimate' in navigator.storage) {
      const estimate = await navigator.storage.estimate();
      return {
        used: estimate.usage || 0,
        quota: estimate.quota || 0,
        available: (estimate.quota || 0) - (estimate.usage || 0),
        usagePercentage: ((estimate.usage || 0) / (estimate.quota || 1)) * 100
      };
    }
    return null;
  }

  async checkStorageHealth() {
    const info = await this.getStorageInfo();
    if (!info) return { status: 'unknown' };

    if (info.usagePercentage > 90) {
      return { status: 'critical', message: 'Storage almost full' };
    } else if (info.usagePercentage > 75) {
      return { status: 'warning', message: 'Storage usage high' };
    } else {
      return { status: 'healthy' };
    }
  }

  formatBytes(bytes: number): string {
    const sizes = ['Bytes', 'KB', 'MB', 'GB'];
    if (bytes === 0) return '0 Bytes';
    const i = Math.floor(Math.log(bytes) / Math.log(1024));
    return Math.round(bytes / Math.pow(1024, i) * 100) / 100 + ' ' + sizes[i];
  }
}

// Usage
const monitor = new StorageMonitor();
const info = await monitor.getStorageInfo();
if (info) {
  console.log(`Storage used: ${monitor.formatBytes(info.used)}`);
  console.log(`Storage available: ${monitor.formatBytes(info.available)}`);
}
```

These performance optimization techniques will help you build responsive applications that handle large datasets efficiently while maintaining good user experience.

For more optimization strategies, see:
- [Cursor Operations](Cursor-Operations) for efficient data iteration
- [Error Handling](Error-Handling) for robust error management
- [Troubleshooting](Troubleshooting) for solving performance issues
