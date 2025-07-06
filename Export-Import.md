# Export and Import

Comprehensive guide to exporting and importing data with React IndexedDB AsyncAPI. Learn how to backup, restore, migrate, and synchronize your IndexedDB data.

## Table of Contents

- [Basic Export Operations](#basic-export-operations)
- [Import Operations](#import-operations)
- [Data Formats](#data-formats)
- [Selective Export/Import](#selective-exportimport)
- [Streaming Operations](#streaming-operations)
- [Data Validation](#data-validation)
- [Backup Strategies](#backup-strategies)
- [Migration Patterns](#migration-patterns)

## Basic Export Operations

### Complete Database Export

```typescript
import { IndexedDBAsyncAPI } from 'react-indexeddb-asyncapi';

class DatabaseExporter {
  constructor(private db: IndexedDBAsyncAPI) {}

  async exportDatabase(): Promise<string> {
    const exportData = {
      metadata: {
        databaseName: this.db.name,
        version: this.db.version,
        exportDate: new Date().toISOString(),
        stores: []
      },
      data: {}
    };

    // Get all store names
    const storeNames = await this.getStoreNames();

    // Export each store
    for (const storeName of storeNames) {
      const storeData = await this.exportStore(storeName);
      exportData.data[storeName] = storeData.records;
      exportData.metadata.stores.push({
        name: storeName,
        recordCount: storeData.count,
        schema: storeData.schema
      });
    }

    return JSON.stringify(exportData, null, 2);
  }

  private async exportStore(storeName: string) {
    // Get all records from the store
    const records = await this.db.getAll(storeName);
    
    // Get store schema information
    const schema = await this.getStoreSchema(storeName);

    return {
      records,
      count: records.length,
      schema
    };
  }

  private async getStoreNames(): Promise<string[]> {
    // This would need to be implemented in the main library
    // For now, we'll assume we know the store names
    return ['users', 'posts', 'settings']; // Replace with actual implementation
  }

  private async getStoreSchema(storeName: string): Promise<any> {
    // Extract schema information
    // This is a simplified version - actual implementation would be more complex
    return {
      keyPath: 'id',
      autoIncrement: true,
      indices: [
        // This would be extracted from the actual store
      ]
    };
  }
}

// Usage
const exporter = new DatabaseExporter(db);
const exportedData = await exporter.exportDatabase();

// Save to file
const blob = new Blob([exportedData], { type: 'application/json' });
const url = URL.createObjectURL(blob);
const link = document.createElement('a');
link.href = url;
link.download = `database-export-${new Date().toISOString().split('T')[0]}.json`;
link.click();
```

### Store-Specific Export

```typescript
class StoreExporter {
  constructor(private db: IndexedDBAsyncAPI) {}

  async exportStore(storeName: string, options: {
    includeMetadata?: boolean;
    dateRange?: { from: Date; to: Date };
    filter?: (record: any) => boolean;
  } = {}): Promise<string> {
    const { includeMetadata = true, dateRange, filter } = options;

    let records = await this.db.getAll(storeName);

    // Apply date range filter
    if (dateRange) {
      records = this.filterByDateRange(records, dateRange);
    }

    // Apply custom filter
    if (filter) {
      records = records.filter(filter);
    }

    const exportData: any = {
      records
    };

    if (includeMetadata) {
      exportData.metadata = {
        storeName,
        recordCount: records.length,
        exportDate: new Date().toISOString(),
        filters: {
          dateRange: dateRange || null,
          customFilter: filter ? 'applied' : null
        }
      };
    }

    return JSON.stringify(exportData, null, 2);
  }

  private filterByDateRange(records: any[], dateRange: { from: Date; to: Date }): any[] {
    return records.filter(record => {
      const recordDate = new Date(record.createdAt || record.updatedAt || record.timestamp);
      return recordDate >= dateRange.from && recordDate <= dateRange.to;
    });
  }
}

// Usage examples
const storeExporter = new StoreExporter(db);

// Export all users
const allUsers = await storeExporter.exportStore('users');

// Export users from last month
const recentUsers = await storeExporter.exportStore('users', {
  dateRange: {
    from: new Date(Date.now() - 30 * 24 * 60 * 60 * 1000),
    to: new Date()
  }
});

// Export active users only
const activeUsers = await storeExporter.exportStore('users', {
  filter: user => user.status === 'active'
});
```

## Import Operations

### Complete Database Import

```typescript
class DatabaseImporter {
  constructor(private db: IndexedDBAsyncAPI) {}

  async importDatabase(
    importData: string,
    options: {
      strategy?: 'replace' | 'merge' | 'append';
      validateSchema?: boolean;
      onProgress?: (current: number, total: number, storeName: string) => void;
    } = {}
  ): Promise<void> {
    const { strategy = 'merge', validateSchema = true, onProgress } = options;
    
    const data = JSON.parse(importData);
    
    // Validate import format
    if (!this.validateImportFormat(data)) {
      throw new Error('Invalid import format');
    }

    // Validate schema compatibility
    if (validateSchema && !await this.validateSchemaCompatibility(data.metadata)) {
      throw new Error('Schema incompatibility detected');
    }

    // Import each store
    const storeNames = Object.keys(data.data);
    let processedStores = 0;

    for (const storeName of storeNames) {
      const storeData = data.data[storeName];
      
      await this.importStore(storeName, storeData, strategy, (current, total) => {
        if (onProgress) {
          onProgress(current, total, storeName);
        }
      });

      processedStores++;
      
      if (onProgress) {
        onProgress(processedStores, storeNames.length, 'completed');
      }
    }
  }

  async importStore(
    storeName: string,
    records: any[],
    strategy: 'replace' | 'merge' | 'append',
    onProgress?: (current: number, total: number) => void
  ): Promise<void> {
    if (strategy === 'replace') {
      await this.db.clear(storeName);
    }

    const total = records.length;
    
    for (let i = 0; i < records.length; i++) {
      const record = records[i];
      
      try {
        switch (strategy) {
          case 'replace':
          case 'append':
            await this.db.add(storeName, record);
            break;
            
          case 'merge':
            await this.mergeRecord(storeName, record);
            break;
        }
      } catch (error) {
        console.warn(`Failed to import record ${i}:`, error);
      }

      if (onProgress && i % 100 === 0) {
        onProgress(i + 1, total);
      }
    }

    if (onProgress) {
      onProgress(total, total);
    }
  }

  private async mergeRecord(storeName: string, newRecord: any): Promise<void> {
    const existingRecord = await this.db.getByID(storeName, newRecord.id);
    
    if (existingRecord) {
      // Merge records - new data takes precedence
      const mergedRecord = { ...existingRecord, ...newRecord };
      await this.db.update(storeName, newRecord.id, mergedRecord);
    } else {
      await this.db.add(storeName, newRecord);
    }
  }

  private validateImportFormat(data: any): boolean {
    return data && 
           data.metadata && 
           data.data && 
           typeof data.metadata === 'object' && 
           typeof data.data === 'object';
  }

  private async validateSchemaCompatibility(metadata: any): Promise<boolean> {
    // This would implement actual schema validation
    // For now, we'll do basic checks
    return metadata.version <= this.db.version;
  }
}

// Usage
const importer = new DatabaseImporter(db);

// Import with progress tracking
await importer.importDatabase(importData, {
  strategy: 'merge',
  onProgress: (current, total, storeName) => {
    console.log(`Importing ${storeName}: ${current}/${total}`);
  }
});
```

## Data Formats

### JSON Format

```typescript
interface ExportFormat {
  metadata: {
    databaseName: string;
    version: number;
    exportDate: string;
    format: 'json' | 'csv' | 'xml';
    stores: Array<{
      name: string;
      recordCount: number;
      schema?: any;
    }>;
  };
  data: Record<string, any[]>;
}

class FormatConverter {
  // Convert to CSV format
  static toCSV(records: any[], storeName: string): string {
    if (records.length === 0) return '';

    // Get all unique keys
    const allKeys = new Set<string>();
    records.forEach(record => {
      Object.keys(record).forEach(key => allKeys.add(key));
    });

    const headers = Array.from(allKeys);
    const csvHeaders = headers.join(',');

    const csvRows = records.map(record => {
      return headers.map(header => {
        const value = record[header];
        if (value === null || value === undefined) return '';
        if (typeof value === 'object') return JSON.stringify(value);
        return String(value).replace(/"/g, '""');
      }).map(value => `"${value}"`).join(',');
    });

    return [csvHeaders, ...csvRows].join('\n');
  }

  // Convert from CSV format
  static fromCSV(csvData: string): any[] {
    const lines = csvData.split('\n').filter(line => line.trim());
    if (lines.length === 0) return [];

    const headers = lines[0].split(',').map(h => h.trim().replace(/^"/, '').replace(/"$/, ''));
    
    return lines.slice(1).map(line => {
      const values = this.parseCSVLine(line);
      const record: any = {};
      
      headers.forEach((header, index) => {
        let value = values[index] || '';
        
        // Try to parse JSON objects
        if (value.startsWith('{') || value.startsWith('[')) {
          try {
            value = JSON.parse(value);
          } catch {
            // Keep as string if not valid JSON
          }
        }
        
        record[header] = value;
      });
      
      return record;
    });
  }

  private static parseCSVLine(line: string): string[] {
    const result: string[] = [];
    let current = '';
    let inQuotes = false;
    
    for (let i = 0; i < line.length; i++) {
      const char = line[i];
      
      if (char === '"') {
        if (inQuotes && line[i + 1] === '"') {
          current += '"';
          i++; // Skip next quote
        } else {
          inQuotes = !inQuotes;
        }
      } else if (char === ',' && !inQuotes) {
        result.push(current);
        current = '';
      } else {
        current += char;
      }
    }
    
    result.push(current);
    return result;
  }

  // Convert to XML format
  static toXML(records: any[], storeName: string): string {
    const xmlHeader = '<?xml version="1.0" encoding="UTF-8"?>\n';
    const recordsXml = records.map(record => {
      const fields = Object.entries(record).map(([key, value]) => {
        const escapedValue = this.escapeXML(String(value));
        return `    <${key}>${escapedValue}</${key}>`;
      }).join('\n');
      
      return `  <record>\n${fields}\n  </record>`;
    }).join('\n');

    return `${xmlHeader}<${storeName}>\n${recordsXml}\n</${storeName}>`;
  }

  private static escapeXML(text: string): string {
    return text
      .replace(/&/g, '&amp;')
      .replace(/</g, '&lt;')
      .replace(/>/g, '&gt;')
      .replace(/"/g, '&quot;')
      .replace(/'/g, '&#39;');
  }
}
```

## Selective Export/Import

### Field-Level Export

```typescript
class SelectiveExporter {
  constructor(private db: IndexedDBAsyncAPI) {}

  async exportFields(
    storeName: string,
    fields: string[],
    options: {
      filter?: (record: any) => boolean;
      transform?: (record: any) => any;
    } = {}
  ): Promise<string> {
    const { filter, transform } = options;
    
    let records = await this.db.getAll(storeName);

    // Apply filter
    if (filter) {
      records = records.filter(filter);
    }

    // Select only specified fields
    const selectedData = records.map(record => {
      const selectedRecord: any = {};
      fields.forEach(field => {
        if (field in record) {
          selectedRecord[field] = record[field];
        }
      });
      return selectedRecord;
    });

    // Apply transformation
    const finalData = transform ? selectedData.map(transform) : selectedData;

    return JSON.stringify({
      metadata: {
        storeName,
        fields,
        recordCount: finalData.length,
        exportDate: new Date().toISOString()
      },
      data: finalData
    }, null, 2);
  }

  // Export specific records by IDs
  async exportByIds(storeName: string, ids: any[]): Promise<string> {
    const records = [];
    
    for (const id of ids) {
      const record = await this.db.getByID(storeName, id);
      if (record) {
        records.push(record);
      }
    }

    return JSON.stringify({
      metadata: {
        storeName,
        recordCount: records.length,
        exportDate: new Date().toISOString(),
        selectedIds: ids
      },
      data: records
    }, null, 2);
  }

  // Export with query criteria
  async exportWithQuery(
    storeName: string,
    indexName: string,
    query: any,
    options: {
      limit?: number;
      transform?: (record: any) => any;
    } = {}
  ): Promise<string> {
    const { limit, transform } = options;
    
    let records = await this.db.getAllFromIndex(storeName, indexName, query);
    
    if (limit) {
      records = records.slice(0, limit);
    }

    const finalData = transform ? records.map(transform) : records;

    return JSON.stringify({
      metadata: {
        storeName,
        indexName,
        query,
        recordCount: finalData.length,
        exportDate: new Date().toISOString()
      },
      data: finalData
    }, null, 2);
  }
}

// Usage examples
const selectiveExporter = new SelectiveExporter(db);

// Export only specific fields
const userBasics = await selectiveExporter.exportFields('users', ['id', 'email', 'name']);

// Export with transformation
const userPublic = await selectiveExporter.exportFields('users', ['id', 'name', 'email'], {
  transform: record => ({
    ...record,
    email: record.email.replace(/(.{2}).*@/, '$1***@') // Mask email
  })
});

// Export active users only
const activeUsersOnly = await selectiveExporter.exportFields('users', ['id', 'name', 'status'], {
  filter: user => user.status === 'active'
});
```

## Streaming Operations

### Streaming Export

```typescript
class StreamingExporter {
  constructor(private db: IndexedDBAsyncAPI) {}

  async* streamExport(storeName: string, batchSize: number = 1000): AsyncGenerator<any[], void, unknown> {
    let cursor = 0;
    let hasMore = true;

    while (hasMore) {
      const batch = await this.getBatch(storeName, cursor, batchSize);
      
      if (batch.length === 0) {
        hasMore = false;
      } else {
        yield batch;
        cursor += batch.length;
        
        if (batch.length < batchSize) {
          hasMore = false;
        }
      }
    }
  }

  private async getBatch(storeName: string, offset: number, limit: number): Promise<any[]> {
    // This is a simplified implementation
    // In practice, you'd use cursors for better performance
    const allRecords = await this.db.getAll(storeName);
    return allRecords.slice(offset, offset + limit);
  }

  // Stream export to file
  async exportToFile(storeName: string, filename: string): Promise<void> {
    const stream = new WritableStream({
      start(controller) {
        // Write JSON array start
        controller.write('[');
      },
      
      write(chunk, controller) {
        const jsonChunk = JSON.stringify(chunk);
        controller.write(jsonChunk);
      },
      
      close(controller) {
        // Write JSON array end
        controller.write(']');
      }
    });

    const writer = stream.getWriter();
    let isFirst = true;

    try {
      for await (const batch of this.streamExport(storeName)) {
        if (!isFirst) {
          await writer.write(',');
        }
        
        await writer.write(batch);
        isFirst = false;
      }
    } finally {
      await writer.close();
    }
  }
}

// Usage
const streamingExporter = new StreamingExporter(db);

// Process large datasets in chunks
for await (const batch of streamingExporter.streamExport('users', 500)) {
  console.log(`Processing batch of ${batch.length} users`);
  // Process batch without loading entire dataset into memory
}
```

### Streaming Import

```typescript
class StreamingImporter {
  constructor(private db: IndexedDBAsyncAPI) {}

  async streamImport(
    storeName: string,
    dataStream: AsyncGenerator<any[], void, unknown>,
    options: {
      batchSize?: number;
      onProgress?: (processed: number) => void;
      onError?: (error: Error, record: any) => void;
    } = {}
  ): Promise<void> {
    const { batchSize = 100, onProgress, onError } = options;
    
    let processed = 0;
    let batch: any[] = [];

    for await (const records of dataStream) {
      for (const record of records) {
        batch.push(record);
        
        if (batch.length >= batchSize) {
          await this.processBatch(storeName, batch, onError);
          processed += batch.length;
          batch = [];
          
          if (onProgress) {
            onProgress(processed);
          }
        }
      }
    }

    // Process remaining records
    if (batch.length > 0) {
      await this.processBatch(storeName, batch, onError);
      processed += batch.length;
      
      if (onProgress) {
        onProgress(processed);
      }
    }
  }

  private async processBatch(
    storeName: string,
    batch: any[],
    onError?: (error: Error, record: any) => void
  ): Promise<void> {
    for (const record of batch) {
      try {
        await this.db.add(storeName, record);
      } catch (error) {
        if (onError) {
          onError(error instanceof Error ? error : new Error('Unknown error'), record);
        } else {
          console.warn('Failed to import record:', record, error);
        }
      }
    }
  }
}
```

## Data Validation

### Validation Framework

```typescript
interface ValidationRule {
  field: string;
  validator: (value: any) => boolean | string;
  required?: boolean;
}

class DataValidator {
  private rules = new Map<string, ValidationRule[]>();

  addRule(storeName: string, rule: ValidationRule): void {
    if (!this.rules.has(storeName)) {
      this.rules.set(storeName, []);
    }
    this.rules.get(storeName)!.push(rule);
  }

  validate(storeName: string, record: any): { valid: boolean; errors: string[] } {
    const storeRules = this.rules.get(storeName) || [];
    const errors: string[] = [];

    for (const rule of storeRules) {
      const value = record[rule.field];
      
      // Check required fields
      if (rule.required && (value === undefined || value === null)) {
        errors.push(`Field '${rule.field}' is required`);
        continue;
      }

      // Skip validation if field is not present and not required
      if (value === undefined || value === null) {
        continue;
      }

      // Run validator
      const result = rule.validator(value);
      if (result !== true) {
        const message = typeof result === 'string' ? result : `Invalid value for field '${rule.field}'`;
        errors.push(message);
      }
    }

    return {
      valid: errors.length === 0,
      errors
    };
  }

  async validateBatch(storeName: string, records: any[]): Promise<{
    valid: any[];
    invalid: Array<{ record: any; errors: string[] }>;
  }> {
    const valid: any[] = [];
    const invalid: Array<{ record: any; errors: string[] }> = [];

    for (const record of records) {
      const validation = this.validate(storeName, record);
      
      if (validation.valid) {
        valid.push(record);
      } else {
        invalid.push({
          record,
          errors: validation.errors
        });
      }
    }

    return { valid, invalid };
  }
}

// Usage
const validator = new DataValidator();

// Add validation rules
validator.addRule('users', {
  field: 'email',
  validator: (value) => {
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    return emailRegex.test(value) || 'Invalid email format';
  },
  required: true
});

validator.addRule('users', {
  field: 'age',
  validator: (value) => {
    return (typeof value === 'number' && value >= 0 && value <= 150) || 'Age must be between 0 and 150';
  }
});

// Validate before import
class ValidatedImporter extends DatabaseImporter {
  constructor(db: IndexedDBAsyncAPI, private validator: DataValidator) {
    super(db);
  }

  async importWithValidation(
    storeName: string,
    records: any[],
    strategy: 'replace' | 'merge' | 'append'
  ): Promise<{ imported: number; failed: number; errors: any[] }> {
    const validation = await this.validator.validateBatch(storeName, records);
    
    // Import valid records
    await super.importStore(storeName, validation.valid, strategy);
    
    return {
      imported: validation.valid.length,
      failed: validation.invalid.length,
      errors: validation.invalid
    };
  }
}
```

## Backup Strategies

### Automated Backup System

```typescript
class BackupManager {
  private backupInterval?: number;
  private isBackupRunning = false;

  constructor(
    private db: IndexedDBAsyncAPI,
    private storage: BackupStorage
  ) {}

  startAutoBackup(intervalMinutes: number = 60): void {
    this.stopAutoBackup(); // Clear any existing interval
    
    this.backupInterval = window.setInterval(async () => {
      if (!this.isBackupRunning) {
        await this.performBackup();
      }
    }, intervalMinutes * 60 * 1000);
  }

  stopAutoBackup(): void {
    if (this.backupInterval) {
      clearInterval(this.backupInterval);
      this.backupInterval = undefined;
    }
  }

  async performBackup(): Promise<string> {
    if (this.isBackupRunning) {
      throw new Error('Backup already in progress');
    }

    this.isBackupRunning = true;
    
    try {
      const exporter = new DatabaseExporter(this.db);
      const backupData = await exporter.exportDatabase();
      
      const backupId = await this.storage.store(backupData);
      console.log(`Backup completed: ${backupId}`);
      
      return backupId;
    } finally {
      this.isBackupRunning = false;
    }
  }

  async restoreBackup(backupId: string): Promise<void> {
    const backupData = await this.storage.retrieve(backupId);
    
    const importer = new DatabaseImporter(this.db);
    await importer.importDatabase(backupData, { strategy: 'replace' });
  }

  async listBackups(): Promise<BackupInfo[]> {
    return await this.storage.list();
  }

  async deleteBackup(backupId: string): Promise<void> {
    await this.storage.delete(backupId);
  }
}

interface BackupStorage {
  store(data: string): Promise<string>;
  retrieve(id: string): Promise<string>;
  list(): Promise<BackupInfo[]>;
  delete(id: string): Promise<void>;
}

interface BackupInfo {
  id: string;
  date: Date;
  size: number;
  metadata?: any;
}

// Local storage implementation
class LocalBackupStorage implements BackupStorage {
  private readonly PREFIX = 'db_backup_';

  async store(data: string): Promise<string> {
    const id = `${Date.now()}_${Math.random().toString(36).substr(2, 9)}`;
    const key = this.PREFIX + id;
    
    localStorage.setItem(key, data);
    
    // Store metadata
    const metadata = {
      id,
      date: new Date(),
      size: data.length
    };
    localStorage.setItem(key + '_meta', JSON.stringify(metadata));
    
    return id;
  }

  async retrieve(id: string): Promise<string> {
    const key = this.PREFIX + id;
    const data = localStorage.getItem(key);
    
    if (!data) {
      throw new Error(`Backup not found: ${id}`);
    }
    
    return data;
  }

  async list(): Promise<BackupInfo[]> {
    const backups: BackupInfo[] = [];
    
    for (let i = 0; i < localStorage.length; i++) {
      const key = localStorage.key(i);
      
      if (key?.startsWith(this.PREFIX) && key.endsWith('_meta')) {
        const metaData = localStorage.getItem(key);
        if (metaData) {
          const metadata = JSON.parse(metaData);
          backups.push({
            ...metadata,
            date: new Date(metadata.date)
          });
        }
      }
    }
    
    return backups.sort((a, b) => b.date.getTime() - a.date.getTime());
  }

  async delete(id: string): Promise<void> {
    const key = this.PREFIX + id;
    localStorage.removeItem(key);
    localStorage.removeItem(key + '_meta');
  }
}

// Usage
const backupStorage = new LocalBackupStorage();
const backupManager = new BackupManager(db, backupStorage);

// Start automatic backups every hour
backupManager.startAutoBackup(60);

// Manual backup
const backupId = await backupManager.performBackup();

// List available backups
const backups = await backupManager.listBackups();
console.log('Available backups:', backups);

// Restore from backup
await backupManager.restoreBackup(backupId);
```

## Migration Patterns

### Version Migration

```typescript
class MigrationManager {
  constructor(private db: IndexedDBAsyncAPI) {}

  async migrateToVersion(targetVersion: number, migrationSteps: MigrationStep[]): Promise<void> {
    const currentVersion = this.db.version;
    
    if (currentVersion >= targetVersion) {
      console.log('Database already at target version or higher');
      return;
    }

    // Create backup before migration
    const backupManager = new BackupManager(this.db, new LocalBackupStorage());
    const backupId = await backupManager.performBackup();
    
    try {
      // Apply migration steps
      for (const step of migrationSteps) {
        if (step.fromVersion >= currentVersion && step.toVersion <= targetVersion) {
          await this.applyMigrationStep(step);
        }
      }
      
      console.log(`Migration completed: ${currentVersion} -> ${targetVersion}`);
      
    } catch (error) {
      console.error('Migration failed, restoring backup:', error);
      await backupManager.restoreBackup(backupId);
      throw error;
    }
  }

  private async applyMigrationStep(step: MigrationStep): Promise<void> {
    console.log(`Applying migration: ${step.fromVersion} -> ${step.toVersion}`);
    
    if (step.dataTransform) {
      // Transform existing data
      for (const storeName of step.affectedStores || []) {
        await this.transformStoreData(storeName, step.dataTransform);
      }
    }
    
    if (step.customLogic) {
      await step.customLogic(this.db);
    }
  }

  private async transformStoreData(
    storeName: string,
    transform: (record: any) => any
  ): Promise<void> {
    const records = await this.db.getAll(storeName);
    
    for (const record of records) {
      const transformed = transform(record);
      if (transformed !== record) {
        await this.db.update(storeName, record.id, transformed);
      }
    }
  }
}

interface MigrationStep {
  fromVersion: number;
  toVersion: number;
  description: string;
  affectedStores?: string[];
  dataTransform?: (record: any) => any;
  customLogic?: (db: IndexedDBAsyncAPI) => Promise<void>;
}

// Example migration steps
const migrationSteps: MigrationStep[] = [
  {
    fromVersion: 1,
    toVersion: 2,
    description: 'Add user preferences',
    affectedStores: ['users'],
    dataTransform: (user) => ({
      ...user,
      preferences: user.preferences || { theme: 'light', notifications: true }
    })
  },
  {
    fromVersion: 2,
    toVersion: 3,
    description: 'Split full name into first and last name',
    affectedStores: ['users'],
    dataTransform: (user) => {
      if (user.fullName && !user.firstName) {
        const [firstName, ...lastNameParts] = user.fullName.split(' ');
        return {
          ...user,
          firstName: firstName || '',
          lastName: lastNameParts.join(' ') || '',
          // Remove old field
          fullName: undefined
        };
      }
      return user;
    }
  }
];

// Usage
const migrationManager = new MigrationManager(db);
await migrationManager.migrateToVersion(3, migrationSteps);
```

---

*For related topics, see [Database Operations](Database-Operations), [Transaction Management](Transaction-Management), and [Performance Optimization](Performance-Optimization).*
