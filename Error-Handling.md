# Error Handling

Comprehensive guide to error handling in React IndexedDB AsyncAPI. Learn best practices for catching, handling, and recovering from database errors.

## Table of Contents

- [Error Types](#error-types)
- [Basic Error Handling](#basic-error-handling)
- [Advanced Error Patterns](#advanced-error-patterns)
- [Retry Mechanisms](#retry-mechanisms)
- [Error Recovery](#error-recovery)
- [Custom Error Classes](#custom-error-classes)
- [Logging and Monitoring](#logging-and-monitoring)
- [Testing Error Scenarios](#testing-error-scenarios)

## Error Types

### Common IndexedDB Errors

```typescript
// Understanding IndexedDB error types
const errorTypes = {
  // Database errors
  'InvalidStateError': 'Database not in correct state for operation',
  'VersionError': 'Database version conflict',
  'ConstraintError': 'Constraint violation (unique index)',
  'DataError': 'Invalid data provided',
  'QuotaExceededError': 'Storage quota exceeded',
  
  // Transaction errors
  'TransactionInactiveError': 'Transaction no longer active',
  'ReadOnlyError': 'Write operation on read-only transaction',
  'AbortError': 'Transaction was aborted',
  
  // Object store errors
  'NotFoundError': 'Object store or record not found',
  'UnknownError': 'Unknown error occurred'
};

// Network and environment errors
interface DatabaseError extends Error {
  name: string;
  code?: number;
  transaction?: IDBTransaction;
  target?: EventTarget;
}
```

### Error Classification

```typescript
class ErrorClassifier {
  static classify(error: Error): 'retryable' | 'permanent' | 'user' | 'system' {
    const errorName = error.name.toLowerCase();
    
    // Retryable errors (temporary issues)
    if (errorName.includes('timeout') || 
        errorName.includes('network') ||
        errorName.includes('abort')) {
      return 'retryable';
    }
    
    // User errors (client-side issues)
    if (errorName.includes('constraint') ||
        errorName.includes('data') ||
        errorName.includes('notfound')) {
      return 'user';
    }
    
    // System errors (permanent issues)
    if (errorName.includes('quota') ||
        errorName.includes('version') ||
        errorName.includes('security')) {
      return 'system';
    }
    
    return 'permanent';
  }

  static isRetryable(error: Error): boolean {
    return this.classify(error) === 'retryable';
  }

  static requiresUserAction(error: Error): boolean {
    const classification = this.classify(error);
    return classification === 'user' || classification === 'system';
  }
}
```

## Basic Error Handling

### Try-Catch Patterns

```typescript
import { IndexedDBAsyncAPI } from 'react-indexeddb-asyncapi';

class BasicErrorHandling {
  constructor(private db: IndexedDBAsyncAPI) {}

  // Simple error handling
  async addUser(userData: any): Promise<{ success: boolean; data?: any; error?: string }> {
    try {
      const result = await this.db.add('users', userData);
      return { success: true, data: result };
    } catch (error) {
      console.error('Failed to add user:', error);
      return { 
        success: false, 
        error: error instanceof Error ? error.message : 'Unknown error' 
      };
    }
  }

  // Specific error handling
  async getUserByEmail(email: string): Promise<any> {
    try {
      const user = await this.db.getFromIndex('users', 'email', email);
      
      if (!user) {
        throw new Error('User not found');
      }
      
      return user;
    } catch (error) {
      if (error instanceof Error) {
        switch (error.name) {
          case 'NotFoundError':
            throw new Error(`User with email ${email} does not exist`);
          case 'InvalidStateError':
            throw new Error('Database is not ready. Please try again.');
          case 'DataError':
            throw new Error('Invalid email format provided');
          default:
            throw new Error(`Database error: ${error.message}`);
        }
      }
      throw error;
    }
  }

  // Validation with error handling
  async updateUserWithValidation(userId: number, updates: any): Promise<any> {
    try {
      // Validate input
      this.validateUserUpdates(updates);
      
      // Check if user exists
      const existingUser = await this.db.getByID('users', userId);
      if (!existingUser) {
        throw new Error('USER_NOT_FOUND');
      }
      
      // Perform update
      const updatedUser = { ...existingUser, ...updates };
      await this.db.update('users', userId, updatedUser);
      
      return updatedUser;
    } catch (error) {
      this.handleUpdateError(error, userId, updates);
      throw error;
    }
  }

  private validateUserUpdates(updates: any): void {
    if (updates.email && !this.isValidEmail(updates.email)) {
      throw new Error('INVALID_EMAIL');
    }
    
    if (updates.age && (updates.age < 0 || updates.age > 150)) {
      throw new Error('INVALID_AGE');
    }
  }

  private isValidEmail(email: string): boolean {
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    return emailRegex.test(email);
  }

  private handleUpdateError(error: any, userId: number, updates: any): void {
    console.error('User update failed:', {
      userId,
      updates,
      error: error.message,
      timestamp: new Date().toISOString()
    });
  }
}
```

### Promise-Based Error Handling

```typescript
class PromiseErrorHandling {
  constructor(private db: IndexedDBAsyncAPI) {}

  // Chain error handling
  async getOrderWithDetails(orderId: number): Promise<any> {
    return this.db.getByID('orders', orderId)
      .then(order => {
        if (!order) {
          throw new Error('Order not found');
        }
        return order;
      })
      .then(order => this.enrichOrderWithCustomer(order))
      .then(order => this.enrichOrderWithItems(order))
      .catch(error => {
        console.error('Failed to get order details:', error);
        
        // Return default or throw custom error
        if (error.message === 'Order not found') {
          return null;
        }
        
        throw new Error(`Unable to load order: ${error.message}`);
      });
  }

  private async enrichOrderWithCustomer(order: any): Promise<any> {
    try {
      const customer = await this.db.getByID('customers', order.customerId);
      return { ...order, customer };
    } catch (error) {
      console.warn('Failed to load customer details:', error);
      return { ...order, customer: null };
    }
  }

  private async enrichOrderWithItems(order: any): Promise<any> {
    try {
      const items = await this.db.getAllFromIndex('order_items', 'orderId', order.id);
      return { ...order, items };
    } catch (error) {
      console.warn('Failed to load order items:', error);
      return { ...order, items: [] };
    }
  }
}
```

## Advanced Error Patterns

### Error Wrapper Class

```typescript
class DatabaseErrorHandler {
  private errorCount = new Map<string, number>();
  private readonly MAX_ERRORS = 5;
  private readonly ERROR_RESET_TIME = 60000; // 1 minute

  constructor(private db: IndexedDBAsyncAPI) {}

  async withErrorHandling<T>(
    operation: () => Promise<T>,
    context: string,
    options: {
      retryCount?: number;
      fallback?: () => Promise<T>;
      skipLogging?: boolean;
    } = {}
  ): Promise<T> {
    const { retryCount = 0, fallback, skipLogging = false } = options;

    try {
      return await operation();
    } catch (error) {
      if (!skipLogging) {
        this.logError(error, context);
      }

      // Check error rate limiting
      if (this.isErrorRateLimited(context)) {
        throw new Error('Too many errors. Please try again later.');
      }

      // Handle specific error types
      const handledError = await this.handleSpecificError(error, context, retryCount);
      if (handledError !== null) {
        return handledError;
      }

      // Try fallback if available
      if (fallback) {
        try {
          return await fallback();
        } catch (fallbackError) {
          console.error('Fallback also failed:', fallbackError);
        }
      }

      throw error;
    }
  }

  private async handleSpecificError(
    error: any, 
    context: string, 
    retryCount: number
  ): Promise<any> {
    switch (error.name) {
      case 'QuotaExceededError':
        return await this.handleQuotaError(error, context);
        
      case 'VersionError':
        return await this.handleVersionError(error, context);
        
      case 'ConstraintError':
        return await this.handleConstraintError(error, context);
        
      case 'TransactionInactiveError':
        if (retryCount < 3) {
          // Short delay and retry
          await this.sleep(100 * (retryCount + 1));
          return null; // Will trigger retry in calling code
        }
        break;
        
      case 'InvalidStateError':
        return await this.handleInvalidStateError(error, context);
    }

    return null;
  }

  private async handleQuotaError(error: any, context: string): Promise<never> {
    // Try to free up space
    const freedSpace = await this.attemptCleanup();
    
    if (freedSpace > 0) {
      throw new Error(`Storage quota exceeded. Freed ${freedSpace} bytes. Please try again.`);
    } else {
      throw new Error('Storage quota exceeded. Please free up browser storage and try again.');
    }
  }

  private async handleVersionError(error: any, context: string): Promise<never> {
    // Database version conflict - need to reload
    throw new Error('Database version conflict. Please refresh the page.');
  }

  private async handleConstraintError(error: any, context: string): Promise<never> {
    // Data constraint violation
    throw new Error('Data constraint violation. Please check your input and try again.');
  }

  private async handleInvalidStateError(error: any, context: string): Promise<never> {
    // Database not ready
    throw new Error('Database is not ready. Please wait and try again.');
  }

  private isErrorRateLimited(context: string): boolean {
    const errorKey = `${context}_errors`;
    const currentCount = this.errorCount.get(errorKey) || 0;
    
    if (currentCount >= this.MAX_ERRORS) {
      return true;
    }
    
    this.errorCount.set(errorKey, currentCount + 1);
    
    // Reset counter after timeout
    setTimeout(() => {
      this.errorCount.delete(errorKey);
    }, this.ERROR_RESET_TIME);
    
    return false;
  }

  private async attemptCleanup(): Promise<number> {
    let freedBytes = 0;
    
    try {
      // Clean up temporary data
      const tempRecords = await this.db.getAllFromIndex('temp_data', 'expires', 
        IDBKeyRange.upperBound(new Date()));
      
      for (const record of tempRecords) {
        await this.db.delete('temp_data', record.id);
        freedBytes += JSON.stringify(record).length;
      }
      
      // Clean up old logs
      const oldLogs = await this.db.getAllFromIndex('logs', 'timestamp',
        IDBKeyRange.upperBound(new Date(Date.now() - 7 * 24 * 60 * 60 * 1000)));
      
      for (const log of oldLogs) {
        await this.db.delete('logs', log.id);
        freedBytes += JSON.stringify(log).length;
      }
      
    } catch (cleanupError) {
      console.error('Cleanup failed:', cleanupError);
    }
    
    return freedBytes;
  }

  private logError(error: any, context: string): void {
    const errorLog = {
      timestamp: new Date().toISOString(),
      context,
      name: error.name,
      message: error.message,
      stack: error.stack,
      userAgent: navigator.userAgent
    };
    
    console.error('Database error:', errorLog);
    
    // Store error in database for analysis (if possible)
    this.storeErrorLog(errorLog).catch(() => {
      // Silent fail - don't create error loop
    });
  }

  private async storeErrorLog(errorLog: any): Promise<void> {
    try {
      await this.db.add('error_logs', errorLog);
    } catch {
      // Store in localStorage as fallback
      const logs = JSON.parse(localStorage.getItem('db_error_logs') || '[]');
      logs.push(errorLog);
      localStorage.setItem('db_error_logs', JSON.stringify(logs.slice(-100))); // Keep last 100
    }
  }

  private sleep(ms: number): Promise<void> {
    return new Promise(resolve => setTimeout(resolve, ms));
  }
}
```

## Retry Mechanisms

### Exponential Backoff Retry

```typescript
class RetryManager {
  async withRetry<T>(
    operation: () => Promise<T>,
    options: {
      maxRetries?: number;
      baseDelay?: number;
      maxDelay?: number;
      backoffFactor?: number;
      shouldRetry?: (error: Error) => boolean;
    } = {}
  ): Promise<T> {
    const {
      maxRetries = 3,
      baseDelay = 100,
      maxDelay = 5000,
      backoffFactor = 2,
      shouldRetry = ErrorClassifier.isRetryable
    } = options;

    let lastError: Error;
    
    for (let attempt = 0; attempt <= maxRetries; attempt++) {
      try {
        return await operation();
      } catch (error) {
        lastError = error instanceof Error ? error : new Error('Unknown error');
        
        // Don't retry on last attempt or if error is not retryable
        if (attempt === maxRetries || !shouldRetry(lastError)) {
          throw lastError;
        }
        
        // Calculate delay with exponential backoff and jitter
        const delay = Math.min(
          baseDelay * Math.pow(backoffFactor, attempt),
          maxDelay
        );
        
        const jitter = delay * 0.1 * Math.random();
        const finalDelay = delay + jitter;
        
        console.warn(`Operation failed (attempt ${attempt + 1}), retrying in ${finalDelay}ms:`, lastError.message);
        
        await this.sleep(finalDelay);
      }
    }
    
    throw lastError!;
  }

  async withCircuitBreaker<T>(
    operation: () => Promise<T>,
    circuitBreakerOptions: {
      failureThreshold?: number;
      resetTimeout?: number;
      monitoringPeriod?: number;
    } = {}
  ): Promise<T> {
    return await this.circuitBreaker.execute(operation, circuitBreakerOptions);
  }

  private circuitBreaker = new CircuitBreaker();

  private sleep(ms: number): Promise<void> {
    return new Promise(resolve => setTimeout(resolve, ms));
  }
}

class CircuitBreaker {
  private states = new Map<string, CircuitBreakerState>();

  async execute<T>(
    operation: () => Promise<T>,
    options: {
      failureThreshold?: number;
      resetTimeout?: number;
      monitoringPeriod?: number;
    } = {}
  ): Promise<T> {
    const operationKey = operation.toString();
    const state = this.getState(operationKey, options);

    // Check circuit breaker state
    if (state.state === 'open') {
      if (Date.now() - state.lastFailTime > state.resetTimeout) {
        state.state = 'half-open';
      } else {
        throw new Error('Circuit breaker is open. Operation blocked.');
      }
    }

    try {
      const result = await operation();
      
      // Reset on success
      if (state.state === 'half-open') {
        state.state = 'closed';
        state.failureCount = 0;
      }
      
      return result;
    } catch (error) {
      state.failureCount++;
      state.lastFailTime = Date.now();
      
      if (state.failureCount >= state.failureThreshold) {
        state.state = 'open';
      }
      
      throw error;
    }
  }

  private getState(
    key: string, 
    options: { failureThreshold?: number; resetTimeout?: number; monitoringPeriod?: number }
  ): CircuitBreakerState {
    if (!this.states.has(key)) {
      this.states.set(key, {
        state: 'closed',
        failureCount: 0,
        lastFailTime: 0,
        failureThreshold: options.failureThreshold || 5,
        resetTimeout: options.resetTimeout || 60000,
        monitoringPeriod: options.monitoringPeriod || 60000
      });
    }
    
    return this.states.get(key)!;
  }
}

interface CircuitBreakerState {
  state: 'closed' | 'open' | 'half-open';
  failureCount: number;
  lastFailTime: number;
  failureThreshold: number;
  resetTimeout: number;
  monitoringPeriod: number;
}
```

## Error Recovery

### Automatic Recovery Strategies

```typescript
class RecoveryManager {
  constructor(private db: IndexedDBAsyncAPI) {}

  async recoverFromError(error: Error, context: string): Promise<boolean> {
    console.log(`Attempting recovery from ${error.name} in ${context}`);

    switch (error.name) {
      case 'QuotaExceededError':
        return await this.recoverFromQuotaError();
        
      case 'VersionError':
        return await this.recoverFromVersionError();
        
      case 'InvalidStateError':
        return await this.recoverFromInvalidState();
        
      case 'CorruptionError':
        return await this.recoverFromCorruption();
        
      default:
        return false;
    }
  }

  private async recoverFromQuotaError(): Promise<boolean> {
    try {
      console.log('Attempting quota recovery...');
      
      // 1. Clear temporary data
      await this.clearTemporaryData();
      
      // 2. Compress old data
      await this.compressOldData();
      
      // 3. Remove duplicate records
      await this.removeDuplicates();
      
      console.log('Quota recovery completed');
      return true;
    } catch (error) {
      console.error('Quota recovery failed:', error);
      return false;
    }
  }

  private async recoverFromVersionError(): Promise<boolean> {
    try {
      console.log('Attempting version recovery...');
      
      // Close current database connection
      this.db.close();
      
      // Reopen with version detection
      await this.db.open();
      
      console.log('Version recovery completed');
      return true;
    } catch (error) {
      console.error('Version recovery failed:', error);
      return false;
    }
  }

  private async recoverFromInvalidState(): Promise<boolean> {
    try {
      console.log('Attempting state recovery...');
      
      // Wait for any pending transactions
      await this.waitForTransactions();
      
      // Reinitialize database connection
      await this.reinitializeConnection();
      
      console.log('State recovery completed');
      return true;
    } catch (error) {
      console.error('State recovery failed:', error);
      return false;
    }
  }

  private async recoverFromCorruption(): Promise<boolean> {
    try {
      console.log('Attempting corruption recovery...');
      
      // Try to export salvageable data
      const salvageableData = await this.salvageData();
      
      // Delete corrupted database
      await this.deleteDatabase();
      
      // Recreate database
      await this.recreateDatabase();
      
      // Import salvaged data
      await this.importSalvagedData(salvageableData);
      
      console.log('Corruption recovery completed');
      return true;
    } catch (error) {
      console.error('Corruption recovery failed:', error);
      return false;
    }
  }

  private async clearTemporaryData(): Promise<void> {
    const stores = ['temp_cache', 'session_data', 'draft_data'];
    
    for (const store of stores) {
      try {
        await this.db.clear(store);
      } catch (error) {
        console.warn(`Failed to clear ${store}:`, error);
      }
    }
  }

  private async compressOldData(): Promise<void> {
    // Compress old log entries
    const oldLogs = await this.db.getAllFromIndex('logs', 'timestamp',
      IDBKeyRange.upperBound(new Date(Date.now() - 30 * 24 * 60 * 60 * 1000)));
    
    if (oldLogs.length > 1000) {
      // Keep only important logs
      const importantLogs = oldLogs.filter(log => log.level === 'error' || log.level === 'warn');
      
      // Remove all old logs
      for (const log of oldLogs) {
        await this.db.delete('logs', log.id);
      }
      
      // Re-add important ones
      for (const log of importantLogs) {
        await this.db.add('logs', { ...log, compressed: true });
      }
    }
  }

  private async removeDuplicates(): Promise<void> {
    // Remove duplicate user records
    const users = await this.db.getAll('users');
    const emailMap = new Map<string, any>();
    const duplicates: any[] = [];
    
    for (const user of users) {
      if (emailMap.has(user.email)) {
        duplicates.push(user);
      } else {
        emailMap.set(user.email, user);
      }
    }
    
    for (const duplicate of duplicates) {
      await this.db.delete('users', duplicate.id);
    }
  }

  private async waitForTransactions(): Promise<void> {
    // Implementation would check for active transactions
    await new Promise(resolve => setTimeout(resolve, 100));
  }

  private async reinitializeConnection(): Promise<void> {
    await this.db.close();
    await this.db.open();
  }

  private async salvageData(): Promise<any> {
    const salvageableData: any = {};
    const stores = ['users', 'settings', 'important_data'];
    
    for (const store of stores) {
      try {
        salvageableData[store] = await this.db.getAll(store);
      } catch (error) {
        console.warn(`Could not salvage data from ${store}:`, error);
        salvageableData[store] = [];
      }
    }
    
    return salvageableData;
  }

  private async deleteDatabase(): Promise<void> {
    return new Promise((resolve, reject) => {
      const deleteRequest = indexedDB.deleteDatabase(this.db.name);
      deleteRequest.onsuccess = () => resolve();
      deleteRequest.onerror = () => reject(deleteRequest.error);
    });
  }

  private async recreateDatabase(): Promise<void> {
    await this.db.open();
  }

  private async importSalvagedData(data: any): Promise<void> {
    for (const [store, records] of Object.entries(data)) {
      if (Array.isArray(records)) {
        for (const record of records) {
          try {
            await this.db.add(store, record);
          } catch (error) {
            console.warn(`Failed to import record to ${store}:`, error);
          }
        }
      }
    }
  }
}
```

## Custom Error Classes

### Domain-Specific Errors

```typescript
// Base database error class
abstract class DatabaseError extends Error {
  abstract readonly code: string;
  abstract readonly category: 'user' | 'system' | 'network' | 'data';
  
  constructor(
    message: string,
    public readonly context?: string,
    public readonly originalError?: Error
  ) {
    super(message);
    this.name = this.constructor.name;
  }

  toJSON() {
    return {
      name: this.name,
      message: this.message,
      code: this.code,
      category: this.category,
      context: this.context,
      timestamp: new Date().toISOString()
    };
  }
}

// User-related errors
class UserNotFoundError extends DatabaseError {
  readonly code = 'USER_NOT_FOUND';
  readonly category = 'user' as const;
  
  constructor(identifier: string) {
    super(`User not found: ${identifier}`);
  }
}

class DuplicateUserError extends DatabaseError {
  readonly code = 'DUPLICATE_USER';
  readonly category = 'user' as const;
  
  constructor(email: string) {
    super(`User already exists with email: ${email}`);
  }
}

class InvalidUserDataError extends DatabaseError {
  readonly code = 'INVALID_USER_DATA';
  readonly category = 'user' as const;
  
  constructor(field: string, value?: any) {
    super(`Invalid user data for field '${field}': ${value}`);
  }
}

// System-related errors
class DatabaseConnectionError extends DatabaseError {
  readonly code = 'DB_CONNECTION_ERROR';
  readonly category = 'system' as const;
  
  constructor(dbName: string, originalError?: Error) {
    super(`Failed to connect to database: ${dbName}`, undefined, originalError);
  }
}

class StorageQuotaError extends DatabaseError {
  readonly code = 'STORAGE_QUOTA_EXCEEDED';
  readonly category = 'system' as const;
  
  constructor(attemptedSize?: number) {
    const message = attemptedSize 
      ? `Storage quota exceeded. Attempted to store ${attemptedSize} bytes.`
      : 'Storage quota exceeded.';
    super(message);
  }
}

// Data-related errors
class DataValidationError extends DatabaseError {
  readonly code = 'DATA_VALIDATION_ERROR';
  readonly category = 'data' as const;
  
  constructor(
    public readonly validationErrors: Array<{ field: string; message: string }>
  ) {
    const errorSummary = validationErrors.map(e => `${e.field}: ${e.message}`).join(', ');
    super(`Data validation failed: ${errorSummary}`);
  }
}

class DataCorruptionError extends DatabaseError {
  readonly code = 'DATA_CORRUPTION';
  readonly category = 'data' as const;
  
  constructor(storeName: string, recordId?: any) {
    const message = recordId 
      ? `Data corruption detected in store '${storeName}', record ID: ${recordId}`
      : `Data corruption detected in store '${storeName}'`;
    super(message);
  }
}

// Error factory
class DatabaseErrorFactory {
  static create(error: any, context?: string): DatabaseError {
    if (error instanceof DatabaseError) {
      return error;
    }

    const errorName = error.name?.toLowerCase() || '';
    const errorMessage = error.message || 'Unknown error';

    switch (errorName) {
      case 'constrainterror':
        if (errorMessage.includes('email')) {
          return new DuplicateUserError(this.extractEmail(errorMessage));
        }
        return new DataValidationError([{ field: 'unknown', message: errorMessage }]);

      case 'notfounderror':
        if (context?.includes('user')) {
          return new UserNotFoundError(context);
        }
        return new DatabaseError(errorMessage, context, error);

      case 'quotaexceedederror':
        return new StorageQuotaError();

      case 'versionerror':
      case 'invalidstateerror':
        return new DatabaseConnectionError('unknown', error);

      case 'dataerror':
        return new DataValidationError([{ field: 'unknown', message: errorMessage }]);

      default:
        return new class extends DatabaseError {
          readonly code = 'UNKNOWN_ERROR';
          readonly category = 'system' as const;
        }(errorMessage, context, error);
    }
  }

  private static extractEmail(message: string): string {
    const emailMatch = message.match(/[\w.-]+@[\w.-]+\.\w+/);
    return emailMatch ? emailMatch[0] : 'unknown';
  }
}

// Usage with enhanced error handling
class EnhancedUserService {
  constructor(private db: IndexedDBAsyncAPI) {}

  async createUser(userData: any): Promise<any> {
    try {
      // Validate data
      this.validateUserData(userData);
      
      // Check for existing user
      const existingUser = await this.db.getFromIndex('users', 'email', userData.email);
      if (existingUser) {
        throw new DuplicateUserError(userData.email);
      }
      
      // Create user
      return await this.db.add('users', userData);
      
    } catch (error) {
      const dbError = DatabaseErrorFactory.create(error, 'createUser');
      
      // Log structured error
      console.error('User creation failed:', dbError.toJSON());
      
      throw dbError;
    }
  }

  async getUserById(id: number): Promise<any> {
    try {
      const user = await this.db.getByID('users', id);
      
      if (!user) {
        throw new UserNotFoundError(id.toString());
      }
      
      return user;
    } catch (error) {
      const dbError = DatabaseErrorFactory.create(error, 'getUserById');
      throw dbError;
    }
  }

  private validateUserData(userData: any): void {
    const errors: Array<{ field: string; message: string }> = [];

    if (!userData.email) {
      errors.push({ field: 'email', message: 'Email is required' });
    } else if (!this.isValidEmail(userData.email)) {
      errors.push({ field: 'email', message: 'Invalid email format' });
    }

    if (!userData.name || userData.name.trim().length === 0) {
      errors.push({ field: 'name', message: 'Name is required' });
    }

    if (userData.age !== undefined && (userData.age < 0 || userData.age > 150)) {
      errors.push({ field: 'age', message: 'Age must be between 0 and 150' });
    }

    if (errors.length > 0) {
      throw new DataValidationError(errors);
    }
  }

  private isValidEmail(email: string): boolean {
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    return emailRegex.test(email);
  }
}
```

## Logging and Monitoring

### Error Logging System

```typescript
interface ErrorLog {
  id?: number;
  timestamp: string;
  level: 'error' | 'warn' | 'info';
  message: string;
  error?: {
    name: string;
    message: string;
    stack?: string;
    code?: string;
    category?: string;
  };
  context?: string;
  userAgent: string;
  url: string;
  userId?: number;
  sessionId: string;
}

class ErrorLogger {
  private sessionId = this.generateSessionId();
  
  constructor(private db: IndexedDBAsyncAPI) {}

  async logError(error: Error, context?: string, level: 'error' | 'warn' = 'error'): Promise<void> {
    const errorLog: ErrorLog = {
      timestamp: new Date().toISOString(),
      level,
      message: error.message,
      error: {
        name: error.name,
        message: error.message,
        stack: error.stack,
        code: (error as any).code,
        category: (error as any).category
      },
      context,
      userAgent: navigator.userAgent,
      url: window.location.href,
      userId: this.getCurrentUserId(),
      sessionId: this.sessionId
    };

    try {
      await this.db.add('error_logs', errorLog);
    } catch (loggingError) {
      // Fallback to console and localStorage
      console.error('Failed to log error to database:', loggingError);
      this.logToLocalStorage(errorLog);
    }
  }

  async getErrorLogs(options: {
    level?: 'error' | 'warn' | 'info';
    fromDate?: Date;
    toDate?: Date;
    limit?: number;
  } = {}): Promise<ErrorLog[]> {
    const { level, fromDate, toDate, limit = 100 } = options;
    
    let logs = await this.db.getAll('error_logs');
    
    // Apply filters
    if (level) {
      logs = logs.filter(log => log.level === level);
    }
    
    if (fromDate) {
      logs = logs.filter(log => new Date(log.timestamp) >= fromDate);
    }
    
    if (toDate) {
      logs = logs.filter(log => new Date(log.timestamp) <= toDate);
    }
    
    // Sort by timestamp (newest first) and limit
    return logs
      .sort((a, b) => new Date(b.timestamp).getTime() - new Date(a.timestamp).getTime())
      .slice(0, limit);
  }

  async getErrorStats(): Promise<{
    totalErrors: number;
    errorsByLevel: Record<string, number>;
    errorsByCategory: Record<string, number>;
    recentErrors: number;
  }> {
    const logs = await this.db.getAll('error_logs');
    const oneDayAgo = new Date(Date.now() - 24 * 60 * 60 * 1000);
    
    const stats = {
      totalErrors: logs.length,
      errorsByLevel: {} as Record<string, number>,
      errorsByCategory: {} as Record<string, number>,
      recentErrors: 0
    };
    
    for (const log of logs) {
      // Count by level
      stats.errorsByLevel[log.level] = (stats.errorsByLevel[log.level] || 0) + 1;
      
      // Count by category
      const category = log.error?.category || 'unknown';
      stats.errorsByCategory[category] = (stats.errorsByCategory[category] || 0) + 1;
      
      // Count recent errors
      if (new Date(log.timestamp) >= oneDayAgo) {
        stats.recentErrors++;
      }
    }
    
    return stats;
  }

  private getCurrentUserId(): number | undefined {
    // Implementation depends on your authentication system
    return undefined;
  }

  private generateSessionId(): string {
    return `${Date.now()}_${Math.random().toString(36).substr(2, 9)}`;
  }

  private logToLocalStorage(errorLog: ErrorLog): void {
    try {
      const logs = JSON.parse(localStorage.getItem('error_logs') || '[]');
      logs.push(errorLog);
      localStorage.setItem('error_logs', JSON.stringify(logs.slice(-50))); // Keep last 50
    } catch (error) {
      console.error('Failed to log to localStorage:', error);
    }
  }
}

// Usage with error boundary
class ErrorMonitor {
  private logger: ErrorLogger;
  private errorHandler: DatabaseErrorHandler;

  constructor(db: IndexedDBAsyncAPI) {
    this.logger = new ErrorLogger(db);
    this.errorHandler = new DatabaseErrorHandler(db);
    
    this.setupGlobalErrorHandling();
  }

  private setupGlobalErrorHandling(): void {
    // Handle unhandled promise rejections
    window.addEventListener('unhandledrejection', (event) => {
      this.logger.logError(
        new Error(event.reason?.message || 'Unhandled promise rejection'),
        'unhandledrejection'
      );
    });

    // Handle global errors
    window.addEventListener('error', (event) => {
      this.logger.logError(
        event.error || new Error(event.message),
        'globalError'
      );
    });
  }

  async handleDatabaseOperation<T>(
    operation: () => Promise<T>,
    context: string
  ): Promise<T> {
    return await this.errorHandler.withErrorHandling(
      operation,
      context,
      {
        fallback: async () => {
          await this.logger.logError(
            new Error('Operation failed with fallback'),
            context,
            'warn'
          );
          throw new Error('Operation failed. Please try again.');
        }
      }
    );
  }
}
```

## Testing Error Scenarios

### Error Simulation

```typescript
class ErrorSimulator {
  constructor(private db: IndexedDBAsyncAPI) {}

  // Simulate quota exceeded error
  async simulateQuotaError(): Promise<void> {
    const largeData = new Array(1000000).fill('x').join('');
    
    try {
      for (let i = 0; i < 1000; i++) {
        await this.db.add('test_data', { data: largeData });
      }
    } catch (error) {
      console.log('Quota error simulated:', error);
      throw error;
    }
  }

  // Simulate constraint violation
  async simulateConstraintError(): Promise<void> {
    const userData = { email: 'test@example.com', name: 'Test User' };
    
    // Add user first time (should succeed)
    await this.db.add('users', userData);
    
    // Try to add same email again (should fail)
    try {
      await this.db.add('users', userData);
    } catch (error) {
      console.log('Constraint error simulated:', error);
      throw error;
    }
  }

  // Simulate version error
  simulateVersionError(): void {
    // This would require opening database with different version
    const conflictingDb = new IndexedDBAsyncAPI({
      databaseName: this.db.name,
      version: this.db.version + 1,
      stores: []
    });
    
    // Attempting to open would cause version conflict
    conflictingDb.openDatabase().catch(error => {
      console.log('Version error simulated:', error);
    });
  }

  // Test error recovery
  async testErrorRecovery(): Promise<void> {
    const recoveryManager = new RecoveryManager(this.db);
    
    const testCases = [
      {
        error: new Error('QuotaExceededError'),
        context: 'testQuotaRecovery'
      },
      {
        error: new Error('VersionError'),
        context: 'testVersionRecovery'
      },
      {
        error: new Error('InvalidStateError'),
        context: 'testStateRecovery'
      }
    ];

    for (const testCase of testCases) {
      testCase.error.name = testCase.context.replace('test', '').replace('Recovery', '');
      
      const recovered = await recoveryManager.recoverFromError(
        testCase.error,
        testCase.context
      );
      
      console.log(`Recovery test ${testCase.context}: ${recovered ? 'PASSED' : 'FAILED'}`);
    }
  }
}

// Usage for testing
const errorTesting = async (db: IndexedDBAsyncAPI) => {
  const simulator = new ErrorSimulator(db);
  const errorHandler = new DatabaseErrorHandler(db);
  
  // Test quota error handling
  try {
    await simulator.simulateQuotaError();
  } catch (error) {
    await errorHandler.withErrorHandling(
      () => Promise.reject(error),
      'quotaTest'
    ).catch(handledError => {
      console.log('Quota error properly handled:', handledError.message);
    });
  }
  
  // Test constraint error handling
  try {
    await simulator.simulateConstraintError();
  } catch (error) {
    const dbError = DatabaseErrorFactory.create(error, 'constraintTest');
    console.log('Constraint error converted:', dbError.toJSON());
  }
  
  // Test recovery mechanisms
  await simulator.testErrorRecovery();
};
```

---

*For related topics, see [Transaction Management](Transaction-Management), [Performance Optimization](Performance-Optimization), and [Troubleshooting](Troubleshooting).*
