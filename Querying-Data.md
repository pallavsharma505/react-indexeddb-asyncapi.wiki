# Querying Data

Advanced querying techniques using React IndexedDB AsyncAPI. Learn how to efficiently retrieve data using indexes, ranges, filters, and cursor-based operations.

## Table of Contents

- [Index-Based Queries](#index-based-queries)
- [Range Queries](#range-queries)
- [Complex Filtering](#complex-filtering)
- [Pagination](#pagination)
- [Sorting and Ordering](#sorting-and-ordering)
- [Compound Index Queries](#compound-index-queries)
- [Full-Text Search Patterns](#full-text-search-patterns)
- [Query Optimization](#query-optimization)

## Index-Based Queries

### Single Value Queries

```typescript
import { IndexedDBAsyncAPI } from 'react-indexeddb-asyncapi';

const db = new IndexedDBAsyncAPI({
  databaseName: 'myapp',
  version: 1,
  stores: [
    {
      name: 'users',
      id: { keyPath: 'id', autoIncrement: true },
      indices: [
        { name: 'email', keyPath: 'email', options: { unique: true } },
        { name: 'status', keyPath: 'status' },
        { name: 'age', keyPath: 'age' }
      ]
    }
  ]
});

// Query by unique index
const getUserByEmail = async (email: string) => {
  return await db.getFromIndex('users', 'email', email);
};

// Query by non-unique index (returns first match)
const getUserByStatus = async (status: string) => {
  return await db.getFromIndex('users', 'status', status);
};

// Get all users with specific status
const getAllUsersByStatus = async (status: string) => {
  return await db.getAllFromIndex('users', 'status', status);
};
```

### Multi-Value Queries

```typescript
// Get multiple users by different criteria
const getActiveUsers = async () => {
  return await db.getAllFromIndex('users', 'status', 'active');
};

const getPendingUsers = async () => {
  return await db.getAllFromIndex('users', 'status', 'pending');
};

// Get users by multiple emails
const getUsersByEmails = async (emails: string[]) => {
  const users = [];
  for (const email of emails) {
    const user = await db.getFromIndex('users', 'email', email);
    if (user) users.push(user);
  }
  return users;
};

// Optimized batch query
const getUsersByEmailsBatch = async (emails: string[]) => {
  const promises = emails.map(email => 
    db.getFromIndex('users', 'email', email)
  );
  const results = await Promise.all(promises);
  return results.filter(user => user !== null);
};
```

## Range Queries

### Numeric Range Queries

```typescript
// Age-based range queries
const getUsersByAgeRange = async (minAge: number, maxAge: number) => {
  const cursor = await db.getAllFromIndex(
    'users',
    'age',
    IDBKeyRange.bound(minAge, maxAge)
  );
  return cursor;
};

// Greater than queries
const getUsersOlderThan = async (minAge: number) => {
  return await db.getAllFromIndex(
    'users',
    'age',
    IDBKeyRange.lowerBound(minAge, false) // false = inclusive
  );
};

// Less than queries
const getUsersYoungerThan = async (maxAge: number) => {
  return await db.getAllFromIndex(
    'users',
    'age',
    IDBKeyRange.upperBound(maxAge, true) // true = exclusive
  );
};
```

### Date Range Queries

```typescript
interface Post {
  id: number;
  title: string;
  content: string;
  createdAt: Date;
  publishedAt?: Date;
}

// Posts created in date range
const getPostsByDateRange = async (startDate: Date, endDate: Date) => {
  return await db.getAllFromIndex(
    'posts',
    'createdAt',
    IDBKeyRange.bound(startDate, endDate)
  );
};

// Recent posts (last 7 days)
const getRecentPosts = async () => {
  const sevenDaysAgo = new Date();
  sevenDaysAgo.setDate(sevenDaysAgo.getDate() - 7);
  
  return await db.getAllFromIndex(
    'posts',
    'createdAt',
    IDBKeyRange.lowerBound(sevenDaysAgo)
  );
};
```

### String Range Queries

```typescript
// Alphabetical range queries
const getUsersByNameRange = async (startName: string, endName: string) => {
  return await db.getAllFromIndex(
    'users',
    'lastName',
    IDBKeyRange.bound(startName, endName)
  );
};

// Names starting with specific letter
const getUsersStartingWith = async (letter: string) => {
  const nextLetter = String.fromCharCode(letter.charCodeAt(0) + 1);
  return await db.getAllFromIndex(
    'users',
    'lastName',
    IDBKeyRange.bound(letter, nextLetter, false, true)
  );
};
```

## Complex Filtering

### Client-Side Filtering

```typescript
// Complex multi-criteria filtering
const getFilteredUsers = async (criteria: {
  minAge?: number;
  maxAge?: number;
  status?: string;
  emailDomain?: string;
}) => {
  let users: any[] = [];

  // Start with most selective index
  if (criteria.status) {
    users = await db.getAllFromIndex('users', 'status', criteria.status);
  } else if (criteria.minAge !== undefined || criteria.maxAge !== undefined) {
    const minAge = criteria.minAge ?? 0;
    const maxAge = criteria.maxAge ?? 120;
    users = await db.getAllFromIndex(
      'users',
      'age',
      IDBKeyRange.bound(minAge, maxAge)
    );
  } else {
    users = await db.getAll('users');
  }

  // Apply additional filters
  return users.filter(user => {
    if (criteria.minAge !== undefined && user.age < criteria.minAge) return false;
    if (criteria.maxAge !== undefined && user.age > criteria.maxAge) return false;
    if (criteria.emailDomain && !user.email.endsWith(criteria.emailDomain)) return false;
    return true;
  });
};
```

### Cursor-Based Filtering

```typescript
// Memory-efficient filtering with cursors
const getFilteredUsersWithCursor = async (
  filter: (user: any) => boolean,
  limit?: number
) => {
  const results: any[] = [];
  let count = 0;

  await db.openCursor('users', cursor => {
    const user = cursor.value;
    
    if (filter(user)) {
      results.push(user);
      count++;
      
      if (limit && count >= limit) {
        return false; // Stop cursor
      }
    }
    
    return true; // Continue cursor
  });

  return results;
};

// Usage
const activeAdults = await getFilteredUsersWithCursor(
  user => user.status === 'active' && user.age >= 18,
  100
);
```

## Pagination

### Offset-Based Pagination

```typescript
const getPaginatedUsers = async (page: number, pageSize: number) => {
  const offset = (page - 1) * pageSize;
  const users = await db.getAll('users');
  
  return {
    data: users.slice(offset, offset + pageSize),
    total: users.length,
    page,
    pageSize,
    totalPages: Math.ceil(users.length / pageSize)
  };
};
```

### Cursor-Based Pagination

```typescript
interface PaginationResult<T> {
  data: T[];
  nextCursor?: string;
  hasMore: boolean;
}

const getPaginatedUsersWithCursor = async (
  cursor?: string,
  limit: number = 20
): Promise<PaginationResult<any>> => {
  const results: any[] = [];
  let hasMore = false;
  let nextCursor: string | undefined;

  await db.openCursor('users', cursorObj => {
    // Skip to cursor position if provided
    if (cursor && cursorObj.primaryKey < cursor) {
      return true;
    }

    results.push(cursorObj.value);

    if (results.length >= limit) {
      hasMore = true;
      nextCursor = cursorObj.primaryKey.toString();
      return false; // Stop cursor
    }

    return true; // Continue cursor
  });

  return {
    data: results,
    nextCursor,
    hasMore
  };
};
```

## Sorting and Ordering

### Index-Based Sorting

```typescript
// Users sorted by age (ascending)
const getUsersSortedByAge = async () => {
  return await db.getAllFromIndex('users', 'age');
};

// Users sorted by age (descending)
const getUsersSortedByAgeDesc = async () => {
  const users: any[] = [];
  
  await db.openCursor('users', cursor => {
    users.push(cursor.value);
    return true;
  }, 'age', 'prev'); // 'prev' for descending order

  return users;
};
```

### Custom Sorting

```typescript
// Client-side sorting for complex criteria
const getUsersSortedCustom = async (
  sortBy: keyof any,
  order: 'asc' | 'desc' = 'asc'
) => {
  const users = await db.getAll('users');
  
  return users.sort((a, b) => {
    const aVal = a[sortBy];
    const bVal = b[sortBy];
    
    if (aVal < bVal) return order === 'asc' ? -1 : 1;
    if (aVal > bVal) return order === 'asc' ? 1 : -1;
    return 0;
  });
};

// Multi-column sorting
const getUsersMultiSort = async () => {
  const users = await db.getAll('users');
  
  return users.sort((a, b) => {
    // Primary sort: status
    if (a.status !== b.status) {
      return a.status.localeCompare(b.status);
    }
    // Secondary sort: age
    return b.age - a.age; // Descending age
  });
};
```

## Compound Index Queries

### Creating Compound Indexes

```typescript
const dbWithCompoundIndexes = new IndexedDBAsyncAPI({
  databaseName: 'advanced',
  version: 1,
  stores: [
    {
      name: 'orders',
      id: { keyPath: 'id', autoIncrement: true },
      indices: [
        { name: 'customer_status', keyPath: ['customerId', 'status'] },
        { name: 'status_date', keyPath: ['status', 'createdAt'] },
        { name: 'customer_date', keyPath: ['customerId', 'createdAt'] }
      ]
    }
  ]
});
```

### Querying Compound Indexes

```typescript
// Exact compound key match
const getCustomerOrdersByStatus = async (customerId: number, status: string) => {
  return await db.getAllFromIndex(
    'orders',
    'customer_status',
    [customerId, status]
  );
};

// Partial compound key match (first part only)
const getAllCustomerOrders = async (customerId: number) => {
  return await db.getAllFromIndex(
    'orders',
    'customer_status',
    IDBKeyRange.bound([customerId], [customerId, {}])
  );
};

// Range queries on compound indexes
const getOrdersByStatusAndDateRange = async (
  status: string,
  startDate: Date,
  endDate: Date
) => {
  return await db.getAllFromIndex(
    'orders',
    'status_date',
    IDBKeyRange.bound([status, startDate], [status, endDate])
  );
};
```

## Full-Text Search Patterns

### Simple Text Search

```typescript
// Create searchable index
const createSearchableIndex = async (record: any) => {
  const searchTerms = [
    record.title?.toLowerCase(),
    record.description?.toLowerCase(),
    record.tags?.join(' ').toLowerCase()
  ].filter(Boolean);

  return {
    ...record,
    searchTerms: searchTerms.join(' ')
  };
};

// Search implementation
const searchPosts = async (query: string): Promise<any[]> => {
  const searchTerms = query.toLowerCase().split(' ');
  const posts = await db.getAll('posts');
  
  return posts.filter(post => {
    const content = post.searchTerms || '';
    return searchTerms.every(term => content.includes(term));
  });
};
```

### Advanced Search with Scoring

```typescript
interface SearchResult {
  item: any;
  score: number;
}

const searchWithScoring = async (query: string): Promise<SearchResult[]> => {
  const searchTerms = query.toLowerCase().split(' ');
  const posts = await db.getAll('posts');
  
  const results = posts.map(post => {
    const content = (post.searchTerms || '').toLowerCase();
    let score = 0;
    
    searchTerms.forEach(term => {
      const matches = (content.match(new RegExp(term, 'g')) || []).length;
      score += matches;
    });
    
    return { item: post, score };
  }).filter(result => result.score > 0);
  
  return results.sort((a, b) => b.score - a.score);
};
```

## Query Optimization

### Performance Best Practices

```typescript
class QueryOptimizer {
  // Use most selective index first
  async getOptimalUsers(criteria: {
    email?: string;
    status?: string;
    ageRange?: [number, number];
  }) {
    // Email is unique - most selective
    if (criteria.email) {
      return [await db.getFromIndex('users', 'email', criteria.email)].filter(Boolean);
    }
    
    // Status is less selective
    if (criteria.status) {
      let users = await db.getAllFromIndex('users', 'status', criteria.status);
      
      if (criteria.ageRange) {
        const [min, max] = criteria.ageRange;
        users = users.filter(user => user.age >= min && user.age <= max);
      }
      
      return users;
    }
    
    // Age range query as fallback
    if (criteria.ageRange) {
      const [min, max] = criteria.ageRange;
      return await db.getAllFromIndex(
        'users',
        'age',
        IDBKeyRange.bound(min, max)
      );
    }
    
    return [];
  }

  // Batch queries for better performance
  async batchQuery<T>(
    queries: Array<() => Promise<T>>
  ): Promise<T[]> {
    return await Promise.all(queries);
  }

  // Cache frequently used queries
  private queryCache = new Map<string, { data: any; timestamp: number }>();
  private CACHE_TTL = 5 * 60 * 1000; // 5 minutes

  async cachedQuery<T>(
    key: string,
    queryFn: () => Promise<T>
  ): Promise<T> {
    const cached = this.queryCache.get(key);
    
    if (cached && Date.now() - cached.timestamp < this.CACHE_TTL) {
      return cached.data;
    }
    
    const result = await queryFn();
    this.queryCache.set(key, { data: result, timestamp: Date.now() });
    
    return result;
  }
}
```

### Query Planning

```typescript
class QueryPlanner {
  // Analyze query complexity
  analyzeQuery(criteria: any): 'simple' | 'moderate' | 'complex' {
    const fieldCount = Object.keys(criteria).length;
    
    if (fieldCount === 1) return 'simple';
    if (fieldCount <= 3) return 'moderate';
    return 'complex';
  }

  // Choose optimal strategy
  async executeOptimalQuery(criteria: any) {
    const complexity = this.analyzeQuery(criteria);
    
    switch (complexity) {
      case 'simple':
        return this.executeSimpleQuery(criteria);
      case 'moderate':
        return this.executeModerateQuery(criteria);
      case 'complex':
        return this.executeComplexQuery(criteria);
    }
  }

  private async executeSimpleQuery(criteria: any) {
    const [field, value] = Object.entries(criteria)[0];
    return await db.getAllFromIndex('users', field, value);
  }

  private async executeModerateQuery(criteria: any) {
    // Use compound index if available
    const compoundKey = this.buildCompoundKey(criteria);
    if (compoundKey) {
      return await db.getAllFromIndex('users', compoundKey.index, compoundKey.value);
    }
    
    // Fallback to filtering
    return this.executeComplexQuery(criteria);
  }

  private async executeComplexQuery(criteria: any) {
    // Use most selective field for initial query
    const selectiveField = this.getMostSelectiveField(criteria);
    let results = await db.getAllFromIndex('users', selectiveField, criteria[selectiveField]);
    
    // Apply remaining filters
    const remainingCriteria = { ...criteria };
    delete remainingCriteria[selectiveField];
    
    return results.filter(item => 
      Object.entries(remainingCriteria).every(([field, value]) => 
        item[field] === value
      )
    );
  }

  private buildCompoundKey(criteria: any): { index: string; value: any } | null {
    // Check for available compound indexes
    const compoundIndexes = ['customer_status', 'status_date', 'customer_date'];
    
    for (const index of compoundIndexes) {
      const fields = index.split('_');
      if (fields.every(field => criteria[field] !== undefined)) {
        return {
          index,
          value: fields.map(field => criteria[field])
        };
      }
    }
    
    return null;
  }

  private getMostSelectiveField(criteria: any): string {
    // Return most selective field based on known cardinality
    const selectivity = {
      email: 1,     // Most selective (unique)
      id: 1,
      status: 10,   // Medium selectivity
      age: 50,      // Less selective
      name: 100     // Least selective
    };
    
    return Object.keys(criteria).reduce((most, field) => 
      (selectivity[field] || 1000) < (selectivity[most] || 1000) ? field : most
    );
  }
}
```

---

*For more advanced patterns, see [Cursor Operations](Cursor-Operations), [Performance Optimization](Performance-Optimization), and [API Reference](API-Reference).*
