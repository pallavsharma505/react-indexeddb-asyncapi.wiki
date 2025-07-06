# TypeScript Guide

Advanced TypeScript usage with React IndexedDB AsyncAPI. Learn how to leverage TypeScript's type system for type-safe database operations, advanced patterns, and optimal developer experience.

## Table of Contents

- [Type-Safe Database Setup](#type-safe-database-setup)
- [Interface Definitions](#interface-definitions)
- [Generic Operations](#generic-operations)
- [Advanced Type Patterns](#advanced-type-patterns)
- [Type Guards and Validation](#type-guards-and-validation)
- [Utility Types](#utility-types)
- [Error Type Safety](#error-type-safety)
- [Migration Type Safety](#migration-type-safety)

## Type-Safe Database Setup

### Defining Store Schemas

```typescript
import { IndexedDBAsyncAPI } from 'react-indexeddb-asyncapi';

// Define your entity interfaces
interface User {
  id: number;
  email: string;
  name: string;
  age: number;
  status: 'active' | 'inactive' | 'pending';
  preferences: UserPreferences;
  createdAt: Date;
  updatedAt: Date;
}

interface UserPreferences {
  theme: 'light' | 'dark' | 'auto';
  notifications: boolean;
  language: string;
}

interface Post {
  id: number;
  title: string;
  content: string;
  authorId: number;
  tags: string[];
  publishedAt?: Date;
  status: 'draft' | 'published' | 'archived';
  metadata: PostMetadata;
}

interface PostMetadata {
  wordCount: number;
  readingTime: number;
  featured: boolean;
}

interface Settings {
  key: string;
  value: any;
  type: 'string' | 'number' | 'boolean' | 'object';
  updatedAt: Date;
}

// Define database schema with strict typing
interface DatabaseSchema {
  users: User;
  posts: Post;
  settings: Settings;
}

type StoreName = keyof DatabaseSchema;
```

### Type-Safe Database Configuration

```typescript
interface TypedStoreConfig<T> {
  name: string;
  id: { keyPath: keyof T; autoIncrement?: boolean };
  indices: Array<{
    name: string;
    keyPath: keyof T | Array<keyof T>;
    options?: IDBIndexParameters;
  }>;
}

const createTypedStore = <T>(config: TypedStoreConfig<T>) => config;

// Type-safe store configurations
const userStoreConfig = createTypedStore<User>({
  name: 'users',
  id: { keyPath: 'id', autoIncrement: true },
  indices: [
    { name: 'email', keyPath: 'email', options: { unique: true } },
    { name: 'status', keyPath: 'status' },
    { name: 'createdAt', keyPath: 'createdAt' }
  ]
});

const postStoreConfig = createTypedStore<Post>({
  name: 'posts',
  id: { keyPath: 'id', autoIncrement: true },
  indices: [
    { name: 'authorId', keyPath: 'authorId' },
    { name: 'status', keyPath: 'status' },
    { name: 'publishedAt', keyPath: 'publishedAt' },
    { name: 'tags', keyPath: 'tags', options: { multiEntry: true } }
  ]
});

// Typed database class
class TypedDatabase {
  private db: IndexedDBAsyncAPI;

  constructor() {
    this.db = new IndexedDBAsyncAPI({
      databaseName: 'TypedAppDB',
      version: 1,
      stores: [userStoreConfig, postStoreConfig]
    });
  }

  async openDatabase(): Promise<void> {
    await this.db.openDatabase();
  }

  // Type-safe store access
  users = new TypedStore<User>(this.db, 'users');
  posts = new TypedStore<Post>(this.db, 'posts');
  settings = new TypedStore<Settings>(this.db, 'settings');
}
```

## Interface Definitions

### Comprehensive Type Definitions

```typescript
// Base entity interface
interface BaseEntity {
  id: number;
  createdAt: Date;
  updatedAt: Date;
}

// Extend base for specific entities
interface User extends BaseEntity {
  email: string;
  name: string;
  age: number;
  status: UserStatus;
  profile: UserProfile;
  permissions: Permission[];
}

// Union types for better type safety
type UserStatus = 'active' | 'inactive' | 'suspended' | 'pending';

interface UserProfile {
  avatar?: string;
  bio?: string;
  website?: string;
  location?: string;
  preferences: UserPreferences;
}

interface Permission {
  resource: string;
  actions: Action[];
}

type Action = 'read' | 'write' | 'delete' | 'admin';

// Generic result types
interface OperationResult<T> {
  success: boolean;
  data?: T;
  error?: string;
  timestamp: Date;
}

interface PaginationResult<T> {
  data: T[];
  total: number;
  page: number;
  pageSize: number;
  hasNext: boolean;
  hasPrevious: boolean;
}

interface QueryOptions<T> {
  filter?: Partial<T>;
  sort?: {
    field: keyof T;
    direction: 'asc' | 'desc';
  };
  pagination?: {
    page: number;
    pageSize: number;
  };
}

// Index-based query types
type IndexName<T> = T extends User ? 'email' | 'status' | 'createdAt' :
                   T extends Post ? 'authorId' | 'status' | 'publishedAt' | 'tags' :
                   string;

// Query value types based on index
type IndexValue<T, K extends IndexName<T>> = 
  T extends User ? 
    K extends 'email' ? string :
    K extends 'status' ? UserStatus :
    K extends 'createdAt' ? Date :
    unknown :
  T extends Post ?
    K extends 'authorId' ? number :
    K extends 'status' ? PostStatus :
    K extends 'publishedAt' ? Date :
    K extends 'tags' ? string :
    unknown :
  unknown;

type PostStatus = 'draft' | 'published' | 'archived';
```

## Generic Operations

### Type-Safe Store Operations

```typescript
class TypedStore<T extends { id: number }> {
  constructor(
    private db: IndexedDBAsyncAPI,
    private storeName: string
  ) {}

  // Type-safe add operation
  async add(record: Omit<T, 'id'>): Promise<T> {
    const result = await this.db.add(this.storeName, record);
    return result as T;
  }

  // Type-safe get operation
  async getById(id: number): Promise<T | null> {
    const result = await this.db.getByID(this.storeName, id);
    return result as T | null;
  }

  // Type-safe update operation
  async update(id: number, updates: Partial<Omit<T, 'id'>>): Promise<T> {
    const result = await this.db.update(this.storeName, id, updates);
    return result as T;
  }

  // Type-safe delete operation
  async delete(id: number): Promise<void> {
    await this.db.delete(this.storeName, id);
  }

  // Type-safe get all operation
  async getAll(limit?: number): Promise<T[]> {
    const results = await this.db.getAll(this.storeName, limit);
    return results as T[];
  }

  // Type-safe index query
  async getByIndex<K extends IndexName<T>>(
    indexName: K,
    value: IndexValue<T, K>
  ): Promise<T | null> {
    const result = await this.db.getFromIndex(this.storeName, indexName as string, value);
    return result as T | null;
  }

  // Type-safe index query (multiple results)
  async getAllByIndex<K extends IndexName<T>>(
    indexName: K,
    value: IndexValue<T, K>
  ): Promise<T[]> {
    const results = await this.db.getAllFromIndex(this.storeName, indexName as string, value);
    return results as T[];
  }

  // Type-safe query with options
  async query(options: QueryOptions<T>): Promise<PaginationResult<T>> {
    const { filter, sort, pagination } = options;
    
    let results = await this.getAll();
    
    // Apply filter
    if (filter) {
      results = this.applyFilter(results, filter);
    }
    
    // Apply sort
    if (sort) {
      results = this.applySort(results, sort);
    }
    
    // Apply pagination
    const total = results.length;
    if (pagination) {
      const start = (pagination.page - 1) * pagination.pageSize;
      const end = start + pagination.pageSize;
      results = results.slice(start, end);
    }
    
    return {
      data: results,
      total,
      page: pagination?.page || 1,
      pageSize: pagination?.pageSize || total,
      hasNext: pagination ? (pagination.page * pagination.pageSize) < total : false,
      hasPrevious: pagination ? pagination.page > 1 : false
    };
  }

  private applyFilter(records: T[], filter: Partial<T>): T[] {
    return records.filter(record => {
      return Object.entries(filter).every(([key, value]) => {
        return record[key as keyof T] === value;
      });
    });
  }

  private applySort(records: T[], sort: { field: keyof T; direction: 'asc' | 'desc' }): T[] {
    return records.sort((a, b) => {
      const aVal = a[sort.field];
      const bVal = b[sort.field];
      
      if (aVal < bVal) return sort.direction === 'asc' ? -1 : 1;
      if (aVal > bVal) return sort.direction === 'asc' ? 1 : -1;
      return 0;
    });
  }
}

// Usage examples with full type safety
const typedDb = new TypedDatabase();

// Type-safe operations
const createUser = async (userData: Omit<User, 'id' | 'createdAt' | 'updatedAt'>) => {
  const user = await typedDb.users.add({
    ...userData,
    createdAt: new Date(),
    updatedAt: new Date()
  });
  return user; // Type: User
};

const getUserByEmail = async (email: string): Promise<User | null> => {
  return await typedDb.users.getByIndex('email', email); // Fully typed
};

const getActiveUsers = async (): Promise<User[]> => {
  return await typedDb.users.getAllByIndex('status', 'active'); // Type-safe
};
```

## Advanced Type Patterns

### Conditional Types and Mapped Types

```typescript
// Conditional types for different operations
type CreateInput<T> = T extends BaseEntity ? Omit<T, 'id' | 'createdAt' | 'updatedAt'> : Omit<T, 'id'>;
type UpdateInput<T> = T extends BaseEntity ? Partial<Omit<T, 'id' | 'createdAt'>> & { updatedAt: Date } : Partial<Omit<T, 'id'>>;

// Mapped types for store operations
type StoreOperations<T> = {
  add(record: CreateInput<T>): Promise<T>;
  update(id: number, record: UpdateInput<T>): Promise<T>;
  delete(id: number): Promise<void>;
  getById(id: number): Promise<T | null>;
  getAll(): Promise<T[]>;
};

// Template literal types for index names
type UserIndexes = 'email' | 'status' | 'createdAt' | 'age' | `${string}_${string}`;
type PostIndexes = 'authorId' | 'status' | 'publishedAt' | 'tags';

// Utility type for extracting store types
type ExtractStoreType<T> = T extends TypedStore<infer U> ? U : never;

// Recursive type for nested field access
type NestedKeyOf<T> = {
  [K in keyof T & (string | number)]: T[K] extends object
    ? `${K}` | `${K}.${NestedKeyOf<T[K]>}`
    : `${K}`;
}[keyof T & (string | number)];

// Type for deep partial updates
type DeepPartial<T> = {
  [P in keyof T]?: T[P] extends object ? DeepPartial<T[P]> : T[P];
};

// Advanced query builder types
interface QueryBuilder<T> {
  where<K extends keyof T>(field: K, operator: ComparisonOperator, value: T[K]): QueryBuilder<T>;
  whereIn<K extends keyof T>(field: K, values: T[K][]): QueryBuilder<T>;
  whereNested<K extends NestedKeyOf<T>>(field: K, operator: ComparisonOperator, value: any): QueryBuilder<T>;
  orderBy<K extends keyof T>(field: K, direction?: 'asc' | 'desc'): QueryBuilder<T>;
  limit(count: number): QueryBuilder<T>;
  offset(count: number): QueryBuilder<T>;
  execute(): Promise<T[]>;
}

type ComparisonOperator = '=' | '!=' | '>' | '>=' | '<' | '<=' | 'like' | 'in';

// Implementation of advanced query builder
class TypedQueryBuilder<T> implements QueryBuilder<T> {
  private conditions: Array<{
    field: string;
    operator: ComparisonOperator;
    value: any;
  }> = [];
  
  private sortField?: keyof T;
  private sortDirection: 'asc' | 'desc' = 'asc';
  private limitCount?: number;
  private offsetCount: number = 0;

  constructor(
    private store: TypedStore<T & { id: number }>
  ) {}

  where<K extends keyof T>(field: K, operator: ComparisonOperator, value: T[K]): QueryBuilder<T> {
    this.conditions.push({ field: field as string, operator, value });
    return this;
  }

  whereIn<K extends keyof T>(field: K, values: T[K][]): QueryBuilder<T> {
    this.conditions.push({ field: field as string, operator: 'in', value: values });
    return this;
  }

  whereNested<K extends NestedKeyOf<T>>(field: K, operator: ComparisonOperator, value: any): QueryBuilder<T> {
    this.conditions.push({ field: field as string, operator, value });
    return this;
  }

  orderBy<K extends keyof T>(field: K, direction: 'asc' | 'desc' = 'asc'): QueryBuilder<T> {
    this.sortField = field;
    this.sortDirection = direction;
    return this;
  }

  limit(count: number): QueryBuilder<T> {
    this.limitCount = count;
    return this;
  }

  offset(count: number): QueryBuilder<T> {
    this.offsetCount = count;
    return this;
  }

  async execute(): Promise<T[]> {
    let results = await this.store.getAll();

    // Apply conditions
    results = results.filter(record => 
      this.conditions.every(condition => 
        this.evaluateCondition(record, condition)
      )
    );

    // Apply sorting
    if (this.sortField) {
      results.sort((a, b) => {
        const aVal = a[this.sortField!];
        const bVal = b[this.sortField!];
        
        if (aVal < bVal) return this.sortDirection === 'asc' ? -1 : 1;
        if (aVal > bVal) return this.sortDirection === 'asc' ? 1 : -1;
        return 0;
      });
    }

    // Apply offset and limit
    const start = this.offsetCount;
    const end = this.limitCount ? start + this.limitCount : undefined;
    
    return results.slice(start, end);
  }

  private evaluateCondition(record: any, condition: { field: string; operator: ComparisonOperator; value: any }): boolean {
    const fieldValue = this.getNestedValue(record, condition.field);
    
    switch (condition.operator) {
      case '=': return fieldValue === condition.value;
      case '!=': return fieldValue !== condition.value;
      case '>': return fieldValue > condition.value;
      case '>=': return fieldValue >= condition.value;
      case '<': return fieldValue < condition.value;
      case '<=': return fieldValue <= condition.value;
      case 'like': return String(fieldValue).includes(String(condition.value));
      case 'in': return Array.isArray(condition.value) && condition.value.includes(fieldValue);
      default: return false;
    }
  }

  private getNestedValue(obj: any, path: string): any {
    return path.split('.').reduce((current, key) => current?.[key], obj);
  }
}

// Enhanced store with query builder
class EnhancedTypedStore<T extends { id: number }> extends TypedStore<T> {
  query(): QueryBuilder<T> {
    return new TypedQueryBuilder(this);
  }

  // Fluent API for common operations
  async findWhere<K extends keyof T>(field: K, value: T[K]): Promise<T[]> {
    return this.query().where(field, '=', value).execute();
  }

  async findFirst<K extends keyof T>(field: K, value: T[K]): Promise<T | null> {
    const results = await this.query().where(field, '=', value).limit(1).execute();
    return results[0] || null;
  }

  async count<K extends keyof T>(field?: K, value?: T[K]): Promise<number> {
    if (field && value !== undefined) {
      const results = await this.findWhere(field, value);
      return results.length;
    }
    const all = await this.getAll();
    return all.length;
  }
}
```

## Type Guards and Validation

### Runtime Type Checking

```typescript
// Type predicates for runtime validation
function isUser(obj: any): obj is User {
  return (
    obj &&
    typeof obj.id === 'number' &&
    typeof obj.email === 'string' &&
    typeof obj.name === 'string' &&
    typeof obj.age === 'number' &&
    ['active', 'inactive', 'pending'].includes(obj.status) &&
    obj.createdAt instanceof Date &&
    obj.updatedAt instanceof Date
  );
}

function isPost(obj: any): obj is Post {
  return (
    obj &&
    typeof obj.id === 'number' &&
    typeof obj.title === 'string' &&
    typeof obj.content === 'string' &&
    typeof obj.authorId === 'number' &&
    Array.isArray(obj.tags) &&
    ['draft', 'published', 'archived'].includes(obj.status)
  );
}

// Generic validation framework
interface Validator<T> {
  validate(obj: any): obj is T;
  validatePartial(obj: any): boolean;
  getErrors(obj: any): string[];
}

class TypeValidator<T> implements Validator<T> {
  constructor(
    private schema: ValidationSchema<T>
  ) {}

  validate(obj: any): obj is T {
    return this.getErrors(obj).length === 0;
  }

  validatePartial(obj: any): boolean {
    // Only validate present fields
    const partialSchema = Object.fromEntries(
      Object.entries(this.schema).filter(([key]) => key in obj)
    );
    return this.validateSchema(obj, partialSchema).length === 0;
  }

  getErrors(obj: any): string[] {
    return this.validateSchema(obj, this.schema);
  }

  private validateSchema(obj: any, schema: any): string[] {
    const errors: string[] = [];
    
    for (const [field, validator] of Object.entries(schema)) {
      const value = obj[field];
      const result = (validator as any)(value);
      
      if (result !== true) {
        errors.push(typeof result === 'string' ? result : `Invalid ${field}`);
      }
    }
    
    return errors;
  }
}

type ValidationSchema<T> = {
  [K in keyof T]: (value: any) => boolean | string;
};

// Validation schemas
const userValidationSchema: ValidationSchema<User> = {
  id: (v) => typeof v === 'number' || 'ID must be a number',
  email: (v) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(v) || 'Invalid email format',
  name: (v) => typeof v === 'string' && v.length > 0 || 'Name is required',
  age: (v) => typeof v === 'number' && v >= 0 && v <= 150 || 'Age must be between 0 and 150',
  status: (v) => ['active', 'inactive', 'pending'].includes(v) || 'Invalid status',
  profile: (v) => typeof v === 'object' && v !== null || 'Profile must be an object',
  permissions: (v) => Array.isArray(v) || 'Permissions must be an array',
  createdAt: (v) => v instanceof Date || 'CreatedAt must be a Date',
  updatedAt: (v) => v instanceof Date || 'UpdatedAt must be a Date'
};

const postValidationSchema: ValidationSchema<Post> = {
  id: (v) => typeof v === 'number' || 'ID must be a number',
  title: (v) => typeof v === 'string' && v.length > 0 || 'Title is required',
  content: (v) => typeof v === 'string' || 'Content must be a string',
  authorId: (v) => typeof v === 'number' || 'Author ID must be a number',
  tags: (v) => Array.isArray(v) && v.every(tag => typeof tag === 'string') || 'Tags must be an array of strings',
  publishedAt: (v) => v === undefined || v instanceof Date || 'PublishedAt must be a Date or undefined',
  status: (v) => ['draft', 'published', 'archived'].includes(v) || 'Invalid status',
  metadata: (v) => typeof v === 'object' && v !== null || 'Metadata must be an object'
};

// Validated store operations
class ValidatedTypedStore<T extends { id: number }> extends EnhancedTypedStore<T> {
  constructor(
    db: IndexedDBAsyncAPI,
    storeName: string,
    private validator: Validator<T>
  ) {
    super(db, storeName);
  }

  async add(record: CreateInput<T>): Promise<T> {
    if (!this.validator.validatePartial(record)) {
      const errors = this.validator.getErrors(record);
      throw new Error(`Validation failed: ${errors.join(', ')}`);
    }
    
    return super.add(record);
  }

  async update(id: number, updates: UpdateInput<T>): Promise<T> {
    if (!this.validator.validatePartial(updates)) {
      const errors = this.validator.getErrors(updates);
      throw new Error(`Validation failed: ${errors.join(', ')}`);
    }
    
    return super.update(id, updates);
  }

  async getById(id: number): Promise<T | null> {
    const result = await super.getById(id);
    
    if (result && !this.validator.validate(result)) {
      console.warn('Invalid data detected in store:', this.validator.getErrors(result));
      return null;
    }
    
    return result;
  }
}

// Factory for creating validated stores
class ValidatedDatabase extends TypedDatabase {
  private userValidator = new TypeValidator(userValidationSchema);
  private postValidator = new TypeValidator(postValidationSchema);

  users = new ValidatedTypedStore(this.db, 'users', this.userValidator);
  posts = new ValidatedTypedStore(this.db, 'posts', this.postValidator);
}
```

## Utility Types

### Database-Specific Utility Types

```typescript
// Extract entity type from store
type EntityType<S> = S extends TypedStore<infer T> ? T : never;

// Pick specific fields for views
type UserSummary = Pick<User, 'id' | 'name' | 'email' | 'status'>;
type PostSummary = Pick<Post, 'id' | 'title' | 'authorId' | 'status' | 'publishedAt'>;

// Create types for API responses
type UserCreateRequest = CreateInput<User>;
type UserUpdateRequest = UpdateInput<User>;
type UserResponse = User;
type UserListResponse = PaginationResult<UserSummary>;

// Projection types for queries
type ProjectionFields<T> = {
  [K in keyof T]?: boolean;
};

type ProjectedResult<T, P extends ProjectionFields<T>> = {
  [K in keyof T as P[K] extends true ? K : never]: T[K];
};

// Relation types
interface UserWithPosts extends User {
  posts: Post[];
}

interface PostWithAuthor extends Post {
  author: User;
}

// Query result types
type SearchResult<T> = {
  items: T[];
  total: number;
  query: string;
  facets?: Record<string, Array<{ value: string; count: number }>>;
};

// Aggregation types
type AggregationResult<T> = {
  count: number;
  sum?: { [K in keyof T]?: number };
  avg?: { [K in keyof T]?: number };
  min?: { [K in keyof T]?: T[K] };
  max?: { [K in keyof T]?: T[K] };
};

// Event types for reactive patterns
type DatabaseEvent<T> = {
  type: 'created' | 'updated' | 'deleted';
  storeName: string;
  entity: T;
  previousEntity?: T;
  timestamp: Date;
};

// Subscription callback types
type SubscriptionCallback<T> = (event: DatabaseEvent<T>) => void;

// Transaction types
type TransactionMode = 'readonly' | 'readwrite';
type TransactionStores = keyof DatabaseSchema;

interface TransactionOptions {
  mode: TransactionMode;
  stores: TransactionStores[];
  timeout?: number;
}

// Batch operation types
interface BatchOperation<T> {
  type: 'create' | 'update' | 'delete';
  data: T;
  id?: number;
}

type BatchResult<T> = {
  successful: T[];
  failed: Array<{
    operation: BatchOperation<T>;
    error: string;
  }>;
};

// Migration types
interface MigrationStep<From, To> {
  version: number;
  transform: (data: From) => To;
  validate?: (data: To) => boolean;
}

type MigrationPlan<T> = MigrationStep<any, T>[];

// Cache types
interface CacheEntry<T> {
  data: T;
  timestamp: number;
  ttl: number;
}

type CacheStrategy = 'memory' | 'indexeddb' | 'hybrid';

// Service layer types
interface ServiceOptions {
  cache?: CacheStrategy;
  validation?: boolean;
  events?: boolean;
  transactions?: boolean;
}

// Repository pattern types
interface Repository<T> {
  create(entity: CreateInput<T>): Promise<T>;
  findById(id: number): Promise<T | null>;
  findAll(options?: QueryOptions<T>): Promise<PaginationResult<T>>;
  update(id: number, updates: UpdateInput<T>): Promise<T>;
  delete(id: number): Promise<void>;
  count(filter?: Partial<T>): Promise<number>;
}

// Implementation of typed repository
class TypedRepository<T extends { id: number }> implements Repository<T> {
  constructor(
    private store: ValidatedTypedStore<T>
  ) {}

  async create(entity: CreateInput<T>): Promise<T> {
    return this.store.add(entity);
  }

  async findById(id: number): Promise<T | null> {
    return this.store.getById(id);
  }

  async findAll(options?: QueryOptions<T>): Promise<PaginationResult<T>> {
    return this.store.query(options || {});
  }

  async update(id: number, updates: UpdateInput<T>): Promise<T> {
    return this.store.update(id, updates);
  }

  async delete(id: number): Promise<void> {
    return this.store.delete(id);
  }

  async count(filter?: Partial<T>): Promise<number> {
    if (filter) {
      const results = await this.store.findWhere(
        Object.keys(filter)[0] as keyof T,
        Object.values(filter)[0] as T[keyof T]
      );
      return results.length;
    }
    return this.store.count();
  }
}
```

## Error Type Safety

### Typed Error Handling

```typescript
// Discriminated union for database errors
type DatabaseError = 
  | { type: 'ValidationError'; field: string; message: string; code: 'VALIDATION_FAILED' }
  | { type: 'NotFoundError'; entityType: string; id: number; code: 'ENTITY_NOT_FOUND' }
  | { type: 'DuplicateError'; field: string; value: any; code: 'DUPLICATE_ENTRY' }
  | { type: 'ConstraintError'; constraint: string; message: string; code: 'CONSTRAINT_VIOLATION' }
  | { type: 'ConnectionError'; reason: string; code: 'CONNECTION_FAILED' }
  | { type: 'QuotaError'; attempted: number; available: number; code: 'QUOTA_EXCEEDED' };

// Result type for operations that can fail
type DatabaseResult<T> = 
  | { success: true; data: T }
  | { success: false; error: DatabaseError };

// Async result wrapper
type AsyncResult<T> = Promise<DatabaseResult<T>>;

// Safe operation wrapper
class SafeOperations {
  static async execute<T>(
    operation: () => Promise<T>
  ): AsyncResult<T> {
    try {
      const data = await operation();
      return { success: true, data };
    } catch (error) {
      return { 
        success: false, 
        error: this.classifyError(error)
      };
    }
  }

  private static classifyError(error: any): DatabaseError {
    if (error.name === 'ConstraintError') {
      return {
        type: 'DuplicateError',
        field: 'unknown',
        value: 'unknown',
        code: 'DUPLICATE_ENTRY'
      };
    }
    
    if (error.name === 'NotFoundError') {
      return {
        type: 'NotFoundError',
        entityType: 'unknown',
        id: 0,
        code: 'ENTITY_NOT_FOUND'
      };
    }
    
    // Default to connection error
    return {
      type: 'ConnectionError',
      reason: error.message || 'Unknown error',
      code: 'CONNECTION_FAILED'
    };
  }
}

// Type-safe service with error handling
class SafeUserService {
  constructor(private userRepo: TypedRepository<User>) {}

  async createUser(userData: UserCreateRequest): AsyncResult<User> {
    return SafeOperations.execute(async () => {
      return this.userRepo.create(userData);
    });
  }

  async getUserById(id: number): AsyncResult<User> {
    return SafeOperations.execute(async () => {
      const user = await this.userRepo.findById(id);
      if (!user) {
        throw { 
          name: 'NotFoundError', 
          entityType: 'User', 
          id 
        };
      }
      return user;
    });
  }

  async updateUser(id: number, updates: UserUpdateRequest): AsyncResult<User> {
    return SafeOperations.execute(async () => {
      return this.userRepo.update(id, updates);
    });
  }
}

// Usage with proper error handling
const handleUserCreation = async (userData: UserCreateRequest) => {
  const result = await safeUserService.createUser(userData);
  
  if (result.success) {
    console.log('User created:', result.data);
    return result.data;
  } else {
    switch (result.error.type) {
      case 'ValidationError':
        console.error(`Validation failed for ${result.error.field}: ${result.error.message}`);
        break;
      case 'DuplicateError':
        console.error(`Duplicate ${result.error.field}: ${result.error.value}`);
        break;
      case 'QuotaError':
        console.error(`Storage quota exceeded: ${result.error.attempted}/${result.error.available}`);
        break;
      default:
        console.error('Unknown error:', result.error);
    }
    throw new Error('User creation failed');
  }
};
```

## Migration Type Safety

### Type-Safe Database Migrations

```typescript
// Version-specific types
namespace V1 {
  export interface User {
    id: number;
    fullName: string;
    email: string;
    createdAt: Date;
  }
}

namespace V2 {
  export interface User {
    id: number;
    firstName: string;
    lastName: string;
    email: string;
    createdAt: Date;
    updatedAt: Date;
  }
}

namespace V3 {
  export interface User {
    id: number;
    firstName: string;
    lastName: string;
    email: string;
    status: 'active' | 'inactive';
    createdAt: Date;
    updatedAt: Date;
  }
}

// Migration functions with type safety
const migrations = {
  v1ToV2: (user: V1.User): V2.User => {
    const [firstName, ...lastNameParts] = user.fullName.split(' ');
    return {
      id: user.id,
      firstName: firstName || '',
      lastName: lastNameParts.join(' ') || '',
      email: user.email,
      createdAt: user.createdAt,
      updatedAt: new Date()
    };
  },

  v2ToV3: (user: V2.User): V3.User => {
    return {
      ...user,
      status: 'active' as const
    };
  }
};

// Type-safe migration runner
class TypeSafeMigrator {
  async migrateToV2(users: V1.User[]): Promise<V2.User[]> {
    return users.map(migrations.v1ToV2);
  }

  async migrateToV3(users: V2.User[]): Promise<V3.User[]> {
    return users.map(migrations.v2ToV3);
  }

  async migrateToLatest(version: number, users: any[]): Promise<V3.User[]> {
    switch (version) {
      case 1:
        const v2Users = await this.migrateToV2(users as V1.User[]);
        return this.migrateToV3(v2Users);
      case 2:
        return this.migrateToV3(users as V2.User[]);
      case 3:
        return users as V3.User[];
      default:
        throw new Error(`Unknown version: ${version}`);
    }
  }
}

// Current type alias for latest version
type CurrentUser = V3.User;

// Export current database interface
export interface CurrentDatabaseSchema {
  users: CurrentUser;
  posts: Post;
  settings: Settings;
}

export type CurrentDatabase = TypedDatabase;
```

---

*For more information on implementing these patterns, see [API Reference](API-Reference), [Basic Concepts](Basic-Concepts), and [Advanced Examples](Complete-Examples).*
