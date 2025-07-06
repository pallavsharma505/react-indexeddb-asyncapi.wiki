# Schema Management

Comprehensive guide to managing database schemas with React IndexedDB AsyncAPI. Learn how to design, version, migrate, and evolve your database schemas over time.

## Table of Contents

- [Schema Design Principles](#schema-design-principles)
- [Schema Definition](#schema-definition)
- [Schema Versioning](#schema-versioning)
- [Schema Migration](#schema-migration)
- [Schema Validation](#schema-validation)
- [Index Management](#index-management)
- [Schema Evolution Patterns](#schema-evolution-patterns)
- [Best Practices](#best-practices)

## Schema Design Principles

### SOLID Principles for Database Design

```typescript
// Single Responsibility: Each store has a clear purpose
interface UserStore {
  id: number;
  email: string;
  name: string;
  // Only user-specific data
}

interface UserPreferences {
  userId: number;
  theme: string;
  notifications: boolean;
  // Separate concerns - preferences are separate from user identity
}

// Open/Closed: Schema should be open for extension, closed for modification
interface BaseEntity {
  id: number;
  createdAt: Date;
  updatedAt: Date;
  version: number; // For optimistic locking
}

interface ExtensibleUser extends BaseEntity {
  email: string;
  name: string;
  metadata?: Record<string, any>; // Allow extensions without schema changes
}

// Liskov Substitution: Subtypes should be substitutable
interface Document extends BaseEntity {
  title: string;
  content: string;
  type: string;
}

interface BlogPost extends Document {
  type: 'blog-post';
  publishedAt?: Date;
  tags: string[];
}

interface Page extends Document {
  type: 'page';
  slug: string;
  isPublic: boolean;
}

// Interface Segregation: Don't force implementation of unused interfaces
interface Readable {
  read(): Promise<any>;
}

interface Writable {
  write(data: any): Promise<void>;
}

interface Deletable {
  delete(id: any): Promise<void>;
}

// Dependency Inversion: Depend on abstractions
interface SchemaManager {
  getCurrentVersion(): number;
  getSchema(version: number): SchemaDefinition;
  migrate(from: number, to: number): Promise<void>;
}
```

### Normalization and Denormalization

```typescript
// Normalized schema (3NF)
interface NormalizedSchema {
  users: {
    id: number;
    email: string;
    name: string;
  };
  
  posts: {
    id: number;
    title: string;
    content: string;
    authorId: number; // Foreign key
  };
  
  categories: {
    id: number;
    name: string;
    description: string;
  };
  
  post_categories: {
    postId: number;
    categoryId: number;
  };
}

// Denormalized schema for performance
interface DenormalizedSchema {
  posts: {
    id: number;
    title: string;
    content: string;
    authorId: number;
    authorName: string;    // Denormalized
    authorEmail: string;   // Denormalized
    categories: Array<{    // Embedded
      id: number;
      name: string;
    }>;
  };
  
  users: {
    id: number;
    email: string;
    name: string;
    postCount: number;     // Denormalized aggregate
    lastPostDate?: Date;   // Denormalized
  };
}

// Hybrid approach - strategic denormalization
interface HybridSchema {
  users: {
    id: number;
    email: string;
    name: string;
    profile: {
      avatar?: string;
      bio?: string;
    };
  };
  
  posts: {
    id: number;
    title: string;
    content: string;
    authorId: number;
    authorName: string;    // Denormalized for display
    metadata: {
      wordCount: number;
      readingTime: number;
      tags: string[];
    };
  };
  
  // Separate aggregation store
  user_stats: {
    userId: number;
    postCount: number;
    totalViews: number;
    lastActive: Date;
  };
}
```

## Schema Definition

### Declarative Schema Definition

```typescript
interface SchemaDefinition {
  version: number;
  stores: StoreDefinition[];
  indices?: GlobalIndexDefinition[];
  constraints?: ConstraintDefinition[];
  migrations?: MigrationDefinition[];
}

interface StoreDefinition {
  name: string;
  keyPath?: string | string[];
  autoIncrement?: boolean;
  indices: IndexDefinition[];
}

interface IndexDefinition {
  name: string;
  keyPath: string | string[];
  unique?: boolean;
  multiEntry?: boolean;
  locale?: string;
}

interface GlobalIndexDefinition {
  name: string;
  stores: string[];
  keyPath: string;
}

interface ConstraintDefinition {
  type: 'unique' | 'foreign_key' | 'check';
  store: string;
  fields: string[];
  reference?: {
    store: string;
    field: string;
  };
  validator?: (value: any) => boolean;
}

// Schema builder for fluent API
class SchemaBuilder {
  private schema: SchemaDefinition = {
    version: 1,
    stores: []
  };

  version(v: number): SchemaBuilder {
    this.schema.version = v;
    return this;
  }

  store(name: string): StoreBuilder {
    return new StoreBuilder(this.schema, name);
  }

  constraint(constraint: ConstraintDefinition): SchemaBuilder {
    if (!this.schema.constraints) {
      this.schema.constraints = [];
    }
    this.schema.constraints.push(constraint);
    return this;
  }

  build(): SchemaDefinition {
    return this.schema;
  }
}

class StoreBuilder {
  private store: StoreDefinition;

  constructor(
    private schema: SchemaDefinition,
    name: string
  ) {
    this.store = {
      name,
      indices: []
    };
    this.schema.stores.push(this.store);
  }

  keyPath(path: string | string[]): StoreBuilder {
    this.store.keyPath = path;
    return this;
  }

  autoIncrement(enabled: boolean = true): StoreBuilder {
    this.store.autoIncrement = enabled;
    return this;
  }

  index(name: string, keyPath: string | string[], options?: {
    unique?: boolean;
    multiEntry?: boolean;
    locale?: string;
  }): StoreBuilder {
    this.store.indices.push({
      name,
      keyPath,
      ...options
    });
    return this;
  }

  uniqueIndex(name: string, keyPath: string): StoreBuilder {
    return this.index(name, keyPath, { unique: true });
  }

  multiEntryIndex(name: string, keyPath: string): StoreBuilder {
    return this.index(name, keyPath, { multiEntry: true });
  }

  compoundIndex(name: string, keyPaths: string[]): StoreBuilder {
    return this.index(name, keyPaths);
  }

  done(): SchemaBuilder {
    return new SchemaBuilder(); // Return to schema level
  }
}

// Usage example
const userSchema = new SchemaBuilder()
  .version(1)
  .store('users')
    .keyPath('id')
    .autoIncrement(true)
    .uniqueIndex('email', 'email')
    .index('status', 'status')
    .index('name_age', ['name', 'age'])
    .done()
  .store('posts')
    .keyPath('id')
    .autoIncrement(true)
    .index('authorId', 'authorId')
    .index('status', 'status')
    .multiEntryIndex('tags', 'tags')
    .done()
  .constraint({
    type: 'foreign_key',
    store: 'posts',
    fields: ['authorId'],
    reference: {
      store: 'users',
      field: 'id'
    }
  })
  .build();
```

### Schema Registry

```typescript
class SchemaRegistry {
  private schemas = new Map<number, SchemaDefinition>();
  private currentVersion: number = 0;

  register(schema: SchemaDefinition): void {
    this.schemas.set(schema.version, schema);
    if (schema.version > this.currentVersion) {
      this.currentVersion = schema.version;
    }
  }

  getSchema(version: number): SchemaDefinition | undefined {
    return this.schemas.get(version);
  }

  getCurrentSchema(): SchemaDefinition {
    const schema = this.schemas.get(this.currentVersion);
    if (!schema) {
      throw new Error('No current schema registered');
    }
    return schema;
  }

  getAllVersions(): number[] {
    return Array.from(this.schemas.keys()).sort((a, b) => a - b);
  }

  getLatestVersion(): number {
    return this.currentVersion;
  }

  validateSchema(schema: SchemaDefinition): { valid: boolean; errors: string[] } {
    const errors: string[] = [];

    // Check for duplicate store names
    const storeNames = new Set<string>();
    for (const store of schema.stores) {
      if (storeNames.has(store.name)) {
        errors.push(`Duplicate store name: ${store.name}`);
      }
      storeNames.add(store.name);

      // Check for duplicate index names within store
      const indexNames = new Set<string>();
      for (const index of store.indices) {
        if (indexNames.has(index.name)) {
          errors.push(`Duplicate index name in store ${store.name}: ${index.name}`);
        }
        indexNames.add(index.name);
      }
    }

    // Validate constraints
    if (schema.constraints) {
      for (const constraint of schema.constraints) {
        const store = schema.stores.find(s => s.name === constraint.store);
        if (!store) {
          errors.push(`Constraint references unknown store: ${constraint.store}`);
        }

        if (constraint.type === 'foreign_key' && constraint.reference) {
          const refStore = schema.stores.find(s => s.name === constraint.reference!.store);
          if (!refStore) {
            errors.push(`Foreign key references unknown store: ${constraint.reference.store}`);
          }
        }
      }
    }

    return {
      valid: errors.length === 0,
      errors
    };
  }
}

// Global schema registry
const schemaRegistry = new SchemaRegistry();

// Register schemas for different versions
schemaRegistry.register(userSchema);
```

## Schema Versioning

### Version Management Strategy

```typescript
interface VersionInfo {
  version: number;
  timestamp: Date;
  description: string;
  breaking: boolean;
  author: string;
}

class SchemaVersionManager {
  private versions: VersionInfo[] = [];
  private currentVersion = 0;

  addVersion(info: Omit<VersionInfo, 'timestamp'>): void {
    const versionInfo: VersionInfo = {
      ...info,
      timestamp: new Date()
    };

    this.versions.push(versionInfo);
    
    if (info.version > this.currentVersion) {
      this.currentVersion = info.version;
    }

    // Sort versions
    this.versions.sort((a, b) => a.version - b.version);
  }

  getVersionInfo(version: number): VersionInfo | undefined {
    return this.versions.find(v => v.version === version);
  }

  getVersionHistory(): VersionInfo[] {
    return [...this.versions];
  }

  isBreakingChange(fromVersion: number, toVersion: number): boolean {
    const relevantVersions = this.versions.filter(
      v => v.version > fromVersion && v.version <= toVersion
    );
    return relevantVersions.some(v => v.breaking);
  }

  getCompatibilityInfo(version: number): {
    compatibleWith: number[];
    incompatibleWith: number[];
  } {
    const compatibleWith: number[] = [];
    const incompatibleWith: number[] = [];

    for (const v of this.versions) {
      if (v.version === version) continue;

      const isCompatible = !this.isBreakingChange(
        Math.min(version, v.version),
        Math.max(version, v.version)
      );

      if (isCompatible) {
        compatibleWith.push(v.version);
      } else {
        incompatibleWith.push(v.version);
      }
    }

    return { compatibleWith, incompatibleWith };
  }
}

// Version definitions
const versionManager = new SchemaVersionManager();

versionManager.addVersion({
  version: 1,
  description: 'Initial schema with users and posts',
  breaking: false,
  author: 'dev-team'
});

versionManager.addVersion({
  version: 2,
  description: 'Added user preferences and post categories',
  breaking: false,
  author: 'dev-team'
});

versionManager.addVersion({
  version: 3,
  description: 'Renamed fullName to firstName/lastName - BREAKING',
  breaking: true,
  author: 'dev-team'
});
```

### Schema Comparison

```typescript
interface SchemaDiff {
  storesAdded: string[];
  storesRemoved: string[];
  storesModified: Array<{
    name: string;
    changes: StoreChange[];
  }>;
}

interface StoreChange {
  type: 'index_added' | 'index_removed' | 'index_modified' | 'keypath_changed';
  details: any;
}

class SchemaComparator {
  compare(oldSchema: SchemaDefinition, newSchema: SchemaDefinition): SchemaDiff {
    const diff: SchemaDiff = {
      storesAdded: [],
      storesRemoved: [],
      storesModified: []
    };

    const oldStoreNames = new Set(oldSchema.stores.map(s => s.name));
    const newStoreNames = new Set(newSchema.stores.map(s => s.name));

    // Find added stores
    for (const store of newSchema.stores) {
      if (!oldStoreNames.has(store.name)) {
        diff.storesAdded.push(store.name);
      }
    }

    // Find removed stores
    for (const store of oldSchema.stores) {
      if (!newStoreNames.has(store.name)) {
        diff.storesRemoved.push(store.name);
      }
    }

    // Find modified stores
    for (const newStore of newSchema.stores) {
      const oldStore = oldSchema.stores.find(s => s.name === newStore.name);
      if (oldStore) {
        const changes = this.compareStores(oldStore, newStore);
        if (changes.length > 0) {
          diff.storesModified.push({
            name: newStore.name,
            changes
          });
        }
      }
    }

    return diff;
  }

  private compareStores(oldStore: StoreDefinition, newStore: StoreDefinition): StoreChange[] {
    const changes: StoreChange[] = [];

    // Check keyPath changes
    if (oldStore.keyPath !== newStore.keyPath) {
      changes.push({
        type: 'keypath_changed',
        details: {
          from: oldStore.keyPath,
          to: newStore.keyPath
        }
      });
    }

    // Check index changes
    const oldIndexNames = new Set(oldStore.indices.map(i => i.name));
    const newIndexNames = new Set(newStore.indices.map(i => i.name));

    // Added indices
    for (const index of newStore.indices) {
      if (!oldIndexNames.has(index.name)) {
        changes.push({
          type: 'index_added',
          details: index
        });
      }
    }

    // Removed indices
    for (const index of oldStore.indices) {
      if (!newIndexNames.has(index.name)) {
        changes.push({
          type: 'index_removed',
          details: index
        });
      }
    }

    // Modified indices
    for (const newIndex of newStore.indices) {
      const oldIndex = oldStore.indices.find(i => i.name === newIndex.name);
      if (oldIndex && !this.indexesEqual(oldIndex, newIndex)) {
        changes.push({
          type: 'index_modified',
          details: {
            from: oldIndex,
            to: newIndex
          }
        });
      }
    }

    return changes;
  }

  private indexesEqual(a: IndexDefinition, b: IndexDefinition): boolean {
    return JSON.stringify(a) === JSON.stringify(b);
  }

  generateMigrationPlan(diff: SchemaDiff): string[] {
    const steps: string[] = [];

    // Remove stores first
    for (const storeName of diff.storesRemoved) {
      steps.push(`DROP STORE ${storeName}`);
    }

    // Modify existing stores
    for (const modification of diff.storesModified) {
      for (const change of modification.changes) {
        switch (change.type) {
          case 'index_added':
            steps.push(`ADD INDEX ${change.details.name} ON ${modification.name}`);
            break;
          case 'index_removed':
            steps.push(`DROP INDEX ${change.details.name} FROM ${modification.name}`);
            break;
          case 'keypath_changed':
            steps.push(`ALTER STORE ${modification.name} SET KEYPATH ${change.details.to}`);
            break;
        }
      }
    }

    // Add new stores last
    for (const storeName of diff.storesAdded) {
      steps.push(`CREATE STORE ${storeName}`);
    }

    return steps;
  }
}
```

## Schema Migration

### Migration Framework

```typescript
interface MigrationContext {
  oldVersion: number;
  newVersion: number;
  transaction: IDBTransaction;
  database: IDBDatabase;
}

interface Migration {
  from: number;
  to: number;
  up: (context: MigrationContext) => Promise<void>;
  down?: (context: MigrationContext) => Promise<void>;
  validate?: (context: MigrationContext) => Promise<boolean>;
}

class SchemaMigrator {
  private migrations: Migration[] = [];

  addMigration(migration: Migration): void {
    this.migrations.push(migration);
    this.migrations.sort((a, b) => a.from - b.from);
  }

  async migrate(database: IDBDatabase, fromVersion: number, toVersion: number): Promise<void> {
    console.log(`Migrating from version ${fromVersion} to ${toVersion}`);

    const migrationPath = this.findMigrationPath(fromVersion, toVersion);
    
    if (!migrationPath) {
      throw new Error(`No migration path found from ${fromVersion} to ${toVersion}`);
    }

    for (const migration of migrationPath) {
      console.log(`Applying migration: ${migration.from} -> ${migration.to}`);
      
      const transaction = database.transaction(
        database.objectStoreNames,
        'versionchange'
      );

      const context: MigrationContext = {
        oldVersion: migration.from,
        newVersion: migration.to,
        transaction,
        database
      };

      try {
        await migration.up(context);
        
        if (migration.validate) {
          const isValid = await migration.validate(context);
          if (!isValid) {
            throw new Error(`Migration validation failed: ${migration.from} -> ${migration.to}`);
          }
        }
        
        console.log(`Migration completed: ${migration.from} -> ${migration.to}`);
      } catch (error) {
        console.error(`Migration failed: ${migration.from} -> ${migration.to}`, error);
        
        if (migration.down) {
          console.log('Attempting rollback...');
          await migration.down(context);
        }
        
        throw error;
      }
    }
  }

  private findMigrationPath(from: number, to: number): Migration[] | null {
    const path: Migration[] = [];
    let currentVersion = from;

    while (currentVersion < to) {
      const nextMigration = this.migrations.find(m => m.from === currentVersion);
      
      if (!nextMigration) {
        return null; // No path found
      }
      
      path.push(nextMigration);
      currentVersion = nextMigration.to;
    }

    return path;
  }

  async rollback(database: IDBDatabase, fromVersion: number, toVersion: number): Promise<void> {
    console.log(`Rolling back from version ${fromVersion} to ${toVersion}`);

    const reversePath = this.findMigrationPath(toVersion, fromVersion)?.reverse();
    
    if (!reversePath) {
      throw new Error(`No rollback path found from ${fromVersion} to ${toVersion}`);
    }

    for (const migration of reversePath) {
      if (!migration.down) {
        throw new Error(`Migration ${migration.from} -> ${migration.to} is not reversible`);
      }

      console.log(`Rolling back migration: ${migration.to} -> ${migration.from}`);
      
      const transaction = database.transaction(
        database.objectStoreNames,
        'versionchange'
      );

      const context: MigrationContext = {
        oldVersion: migration.to,
        newVersion: migration.from,
        transaction,
        database
      };

      await migration.down(context);
    }
  }
}

// Example migrations
const migrator = new SchemaMigrator();

// Migration from v1 to v2: Add user preferences
migrator.addMigration({
  from: 1,
  to: 2,
  async up(context) {
    // Create user_preferences store
    const prefsStore = context.database.createObjectStore('user_preferences', {
      keyPath: 'userId'
    });
    
    prefsStore.createIndex('theme', 'theme');
    
    // Migrate existing users to have default preferences
    const userStore = context.transaction.objectStore('users');
    const cursor = userStore.openCursor();
    
    cursor.onsuccess = (event) => {
      const cursor = (event.target as IDBRequest).result;
      if (cursor) {
        const user = cursor.value;
        
        // Add default preferences
        prefsStore.add({
          userId: user.id,
          theme: 'light',
          notifications: true,
          language: 'en'
        });
        
        cursor.continue();
      }
    };
  },
  
  async down(context) {
    // Remove user_preferences store
    context.database.deleteObjectStore('user_preferences');
  },
  
  async validate(context) {
    // Check that user_preferences store exists
    return context.database.objectStoreNames.contains('user_preferences');
  }
});

// Migration from v2 to v3: Split fullName into firstName/lastName
migrator.addMigration({
  from: 2,
  to: 3,
  async up(context) {
    const userStore = context.transaction.objectStore('users');
    const newUsers: any[] = [];
    
    // Collect all users first
    const cursor = userStore.openCursor();
    cursor.onsuccess = (event) => {
      const cursor = (event.target as IDBRequest).result;
      if (cursor) {
        const user = cursor.value;
        
        if (user.fullName) {
          const [firstName, ...lastNameParts] = user.fullName.split(' ');
          user.firstName = firstName || '';
          user.lastName = lastNameParts.join(' ') || '';
          delete user.fullName;
        }
        
        newUsers.push(user);
        cursor.continue();
      } else {
        // Update all users
        newUsers.forEach(user => {
          userStore.put(user);
        });
      }
    };
  },
  
  async down(context) {
    const userStore = context.transaction.objectStore('users');
    const cursor = userStore.openCursor();
    
    cursor.onsuccess = (event) => {
      const cursor = (event.target as IDBRequest).result;
      if (cursor) {
        const user = cursor.value;
        
        if (user.firstName || user.lastName) {
          user.fullName = `${user.firstName} ${user.lastName}`.trim();
          delete user.firstName;
          delete user.lastName;
          cursor.update(user);
        }
        
        cursor.continue();
      }
    };
  }
});
```

## Schema Validation

### Runtime Schema Validation

```typescript
interface ValidationRule {
  field: string;
  required?: boolean;
  type?: 'string' | 'number' | 'boolean' | 'object' | 'array' | 'date';
  validator?: (value: any) => boolean | string;
  constraints?: {
    min?: number;
    max?: number;
    pattern?: RegExp;
    enum?: any[];
  };
}

interface StoreValidationSchema {
  storeName: string;
  rules: ValidationRule[];
}

class SchemaValidator {
  private storeSchemas = new Map<string, StoreValidationSchema>();

  addStoreSchema(schema: StoreValidationSchema): void {
    this.storeSchemas.set(schema.storeName, schema);
  }

  validateRecord(storeName: string, record: any): { valid: boolean; errors: string[] } {
    const schema = this.storeSchemas.get(storeName);
    if (!schema) {
      return { valid: true, errors: [] };
    }

    const errors: string[] = [];

    for (const rule of schema.rules) {
      const value = record[rule.field];
      
      // Check required fields
      if (rule.required && (value === undefined || value === null)) {
        errors.push(`Field '${rule.field}' is required`);
        continue;
      }

      // Skip further validation if field is not present and not required
      if (value === undefined || value === null) {
        continue;
      }

      // Type validation
      if (rule.type && !this.validateType(value, rule.type)) {
        errors.push(`Field '${rule.field}' must be of type ${rule.type}`);
        continue;
      }

      // Constraint validation
      if (rule.constraints) {
        const constraintErrors = this.validateConstraints(rule.field, value, rule.constraints);
        errors.push(...constraintErrors);
      }

      // Custom validator
      if (rule.validator) {
        const result = rule.validator(value);
        if (result !== true) {
          const message = typeof result === 'string' ? result : `Invalid value for field '${rule.field}'`;
          errors.push(message);
        }
      }
    }

    return {
      valid: errors.length === 0,
      errors
    };
  }

  private validateType(value: any, expectedType: string): boolean {
    switch (expectedType) {
      case 'string':
        return typeof value === 'string';
      case 'number':
        return typeof value === 'number' && !isNaN(value);
      case 'boolean':
        return typeof value === 'boolean';
      case 'object':
        return typeof value === 'object' && value !== null && !Array.isArray(value);
      case 'array':
        return Array.isArray(value);
      case 'date':
        return value instanceof Date;
      default:
        return true;
    }
  }

  private validateConstraints(
    fieldName: string,
    value: any,
    constraints: NonNullable<ValidationRule['constraints']>
  ): string[] {
    const errors: string[] = [];

    if (constraints.min !== undefined) {
      if (typeof value === 'number' && value < constraints.min) {
        errors.push(`Field '${fieldName}' must be at least ${constraints.min}`);
      } else if (typeof value === 'string' && value.length < constraints.min) {
        errors.push(`Field '${fieldName}' must be at least ${constraints.min} characters`);
      } else if (Array.isArray(value) && value.length < constraints.min) {
        errors.push(`Field '${fieldName}' must have at least ${constraints.min} items`);
      }
    }

    if (constraints.max !== undefined) {
      if (typeof value === 'number' && value > constraints.max) {
        errors.push(`Field '${fieldName}' must be at most ${constraints.max}`);
      } else if (typeof value === 'string' && value.length > constraints.max) {
        errors.push(`Field '${fieldName}' must be at most ${constraints.max} characters`);
      } else if (Array.isArray(value) && value.length > constraints.max) {
        errors.push(`Field '${fieldName}' must have at most ${constraints.max} items`);
      }
    }

    if (constraints.pattern && typeof value === 'string') {
      if (!constraints.pattern.test(value)) {
        errors.push(`Field '${fieldName}' does not match required pattern`);
      }
    }

    if (constraints.enum && !constraints.enum.includes(value)) {
      errors.push(`Field '${fieldName}' must be one of: ${constraints.enum.join(', ')}`);
    }

    return errors;
  }
}

// Example validation schemas
const validator = new SchemaValidator();

validator.addStoreSchema({
  storeName: 'users',
  rules: [
    {
      field: 'id',
      required: true,
      type: 'number',
      constraints: { min: 1 }
    },
    {
      field: 'email',
      required: true,
      type: 'string',
      constraints: { 
        pattern: /^[^\s@]+@[^\s@]+\.[^\s@]+$/,
        max: 254
      }
    },
    {
      field: 'name',
      required: true,
      type: 'string',
      constraints: { min: 1, max: 100 }
    },
    {
      field: 'age',
      type: 'number',
      constraints: { min: 0, max: 150 }
    },
    {
      field: 'status',
      required: true,
      type: 'string',
      constraints: { enum: ['active', 'inactive', 'pending'] }
    }
  ]
});

validator.addStoreSchema({
  storeName: 'posts',
  rules: [
    {
      field: 'title',
      required: true,
      type: 'string',
      constraints: { min: 1, max: 200 }
    },
    {
      field: 'content',
      required: true,
      type: 'string',
      constraints: { min: 1 }
    },
    {
      field: 'authorId',
      required: true,
      type: 'number'
    },
    {
      field: 'tags',
      type: 'array',
      validator: (tags) => {
        if (!Array.isArray(tags)) return 'Tags must be an array';
        return tags.every(tag => typeof tag === 'string') || 'All tags must be strings';
      }
    }
  ]
});
```

## Index Management

### Index Optimization

```typescript
interface IndexAnalysis {
  name: string;
  storeName: string;
  keyPath: string | string[];
  unique: boolean;
  multiEntry: boolean;
  usage: {
    queries: number;
    lastUsed?: Date;
    avgQueryTime: number;
    selectivity: number; // Percentage of unique values
  };
  recommendations: string[];
}

class IndexAnalyzer {
  private usageStats = new Map<string, any>();

  analyzeIndex(storeName: string, indexName: string, records: any[]): IndexAnalysis {
    const stats = this.usageStats.get(`${storeName}.${indexName}`) || {
      queries: 0,
      totalQueryTime: 0,
      lastUsed: null
    };

    // Calculate selectivity
    const keyPath = this.getIndexKeyPath(storeName, indexName);
    const values = records.map(record => this.extractKeyValue(record, keyPath));
    const uniqueValues = new Set(values.filter(v => v !== undefined));
    const selectivity = uniqueValues.size / values.length;

    const analysis: IndexAnalysis = {
      name: indexName,
      storeName,
      keyPath,
      unique: false, // Would need to check schema
      multiEntry: false, // Would need to check schema
      usage: {
        queries: stats.queries,
        lastUsed: stats.lastUsed,
        avgQueryTime: stats.queries > 0 ? stats.totalQueryTime / stats.queries : 0,
        selectivity
      },
      recommendations: []
    };

    // Generate recommendations
    if (analysis.usage.selectivity < 0.1) {
      analysis.recommendations.push('Low selectivity - consider compound index');
    }

    if (analysis.usage.queries === 0) {
      analysis.recommendations.push('Unused index - consider removal');
    }

    if (analysis.usage.avgQueryTime > 100) {
      analysis.recommendations.push('Slow queries - consider optimization');
    }

    return analysis;
  }

  recordQueryUsage(storeName: string, indexName: string, queryTime: number): void {
    const key = `${storeName}.${indexName}`;
    const stats = this.usageStats.get(key) || {
      queries: 0,
      totalQueryTime: 0,
      lastUsed: null
    };

    stats.queries++;
    stats.totalQueryTime += queryTime;
    stats.lastUsed = new Date();

    this.usageStats.set(key, stats);
  }

  suggestIndices(storeName: string, queryPatterns: QueryPattern[]): IndexSuggestion[] {
    const suggestions: IndexSuggestion[] = [];

    for (const pattern of queryPatterns) {
      if (pattern.fields.length === 1) {
        suggestions.push({
          type: 'simple',
          name: pattern.fields[0],
          keyPath: pattern.fields[0],
          reason: `Frequently queried field: ${pattern.frequency} times`
        });
      } else if (pattern.fields.length > 1) {
        suggestions.push({
          type: 'compound',
          name: pattern.fields.join('_'),
          keyPath: pattern.fields,
          reason: `Compound query pattern: ${pattern.frequency} times`
        });
      }
    }

    return suggestions;
  }

  private getIndexKeyPath(storeName: string, indexName: string): string | string[] {
    // This would need to query the actual schema
    return indexName; // Simplified
  }

  private extractKeyValue(record: any, keyPath: string | string[]): any {
    if (typeof keyPath === 'string') {
      return record[keyPath];
    } else {
      return keyPath.map(path => record[path]);
    }
  }
}

interface QueryPattern {
  fields: string[];
  frequency: number;
  avgTime: number;
}

interface IndexSuggestion {
  type: 'simple' | 'compound' | 'multientry';
  name: string;
  keyPath: string | string[];
  reason: string;
}
```

## Schema Evolution Patterns

### Backward Compatibility Patterns

```typescript
// Additive changes (backward compatible)
interface UserV1 {
  id: number;
  name: string;
  email: string;
}

interface UserV2 extends UserV1 {
  // Add optional fields
  age?: number;
  preferences?: UserPreferences;
}

// Field renaming (breaking change)
interface UserV3 {
  id: number;
  firstName: string; // was: name
  lastName: string;  // new field
  email: string;
  age?: number;
  preferences?: UserPreferences;
}

// Type changes (breaking change)
interface UserV4 {
  id: number;
  firstName: string;
  lastName: string;
  email: string;
  age?: number;
  status: UserStatus; // was: string, now: enum
  preferences?: UserPreferences;
}

// Schema evolution strategies
class SchemaEvolutionManager {
  // Strategy 1: Versioned fields
  handleVersionedFields(record: any, version: number): any {
    switch (version) {
      case 1:
        return {
          ...record,
          _version: 1
        };
      case 2:
        return {
          ...record,
          age: record.age || null,
          preferences: record.preferences || {},
          _version: 2
        };
      case 3:
        const [firstName, ...lastNameParts] = (record.name || '').split(' ');
        return {
          ...record,
          firstName: firstName || '',
          lastName: lastNameParts.join(' ') || '',
          name: undefined, // Mark as deprecated
          _version: 3
        };
      default:
        return record;
    }
  }

  // Strategy 2: Shadow columns
  createShadowVersion(record: any): any {
    return {
      ...record,
      _legacy: {
        name: record.firstName + ' ' + record.lastName // Keep old format
      }
    };
  }

  // Strategy 3: Adapter pattern
  createAdapter(fromVersion: number, toVersion: number): (record: any) => any {
    return (record: any) => {
      let adapted = record;
      
      for (let v = fromVersion; v < toVersion; v++) {
        adapted = this.handleVersionedFields(adapted, v + 1);
      }
      
      return adapted;
    };
  }

  // Strategy 4: Multi-version support
  supportMultipleVersions(record: any): {
    v1: UserV1;
    v2: UserV2;
    v3: UserV3;
    current: UserV4;
  } {
    const current = record as UserV4;
    
    return {
      v1: {
        id: current.id,
        name: `${current.firstName} ${current.lastName}`,
        email: current.email
      },
      v2: {
        id: current.id,
        name: `${current.firstName} ${current.lastName}`,
        email: current.email,
        age: current.age,
        preferences: current.preferences
      },
      v3: {
        id: current.id,
        firstName: current.firstName,
        lastName: current.lastName,
        email: current.email,
        age: current.age,
        preferences: current.preferences
      },
      current
    };
  }
}
```

## Best Practices

### Schema Design Guidelines

```typescript
// 1. Use consistent naming conventions
interface NamingConventions {
  // PascalCase for interfaces
  UserProfile: {};
  
  // camelCase for fields
  userId: number;
  createdAt: Date;
  
  // Descriptive index names
  user_email_unique: string;
  post_author_status_compound: string;
}

// 2. Design for extensibility
interface ExtensibleDesign {
  id: number;
  
  // Use metadata for extensions
  metadata: Record<string, any>;
  
  // Version field for schema evolution
  schemaVersion: number;
  
  // Extension points
  extensions?: Record<string, any>;
}

// 3. Optimize for common queries
const optimizedSchema = new SchemaBuilder()
  .store('posts')
    .keyPath('id')
    .autoIncrement(true)
    // Index for common filters
    .index('status', 'status')
    .index('publishedAt', 'publishedAt')
    // Compound index for common combinations
    .compoundIndex('author_status', ['authorId', 'status'])
    .compoundIndex('status_date', ['status', 'publishedAt'])
    .done()
  .build();

// 4. Handle data evolution gracefully
class GracefulEvolution {
  static migrateRecord<T>(record: any, migrations: Array<(r: any) => any>): T {
    return migrations.reduce((acc, migration) => migration(acc), record);
  }

  static validateOrMigrate<T>(
    record: any,
    validator: (r: any) => r is T,
    migrator: (r: any) => T
  ): T {
    if (validator(record)) {
      return record;
    }
    return migrator(record);
  }
}

// 5. Performance considerations
const performanceGuidelines = {
  // Limit index count per store
  maxIndicesPerStore: 5,
  
  // Use compound indices wisely
  compoundIndexPattern: 'most_selective_field_first',
  
  // Avoid over-indexing
  indexOnlyFrequentlyQueriedFields: true,
  
  // Use appropriate data types
  preferNumbersOverStringsForIds: true,
  
  // Minimize record size
  avoidLargeEmbeddedObjects: true
};

// 6. Schema documentation
interface DocumentedSchema {
  /** Primary key, auto-incrementing integer */
  id: number;
  
  /** User's email address, must be unique, max 254 chars */
  email: string;
  
  /** Full name for display purposes */
  name: string;
  
  /** Account status - active users can log in */
  status: 'active' | 'inactive' | 'pending';
  
  /** ISO 8601 timestamp of account creation */
  createdAt: Date;
  
  /** User preferences, stored as JSON object */
  preferences: {
    /** UI theme preference */
    theme: 'light' | 'dark' | 'auto';
    
    /** Email notification settings */
    notifications: boolean;
  };
}
```

---

*For more advanced schema patterns and examples, see [Database Operations](Database-Operations), [Migration Guide](Migration-Guide), and [Performance Optimization](Performance-Optimization).*
