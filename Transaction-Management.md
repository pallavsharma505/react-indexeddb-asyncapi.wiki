# Transaction Management

Comprehensive guide to managing transactions in React IndexedDB AsyncAPI. Learn how to use transactions for data consistency, performance optimization, and complex operations.

## Table of Contents

- [Transaction Basics](#transaction-basics)
- [Transaction Types](#transaction-types)
- [Manual Transaction Control](#manual-transaction-control)
- [Batch Operations](#batch-operations)
- [Transaction Scoping](#transaction-scoping)
- [Error Handling in Transactions](#error-handling-in-transactions)
- [Performance Optimization](#performance-optimization)
- [Advanced Patterns](#advanced-patterns)

## Transaction Basics

### Understanding IndexedDB Transactions

IndexedDB transactions provide ACID properties:
- **Atomicity**: All operations succeed or all fail
- **Consistency**: Database remains in valid state
- **Isolation**: Concurrent transactions don't interfere
- **Durability**: Committed changes persist

```typescript
import { IndexedDBAsyncAPI } from 'react-indexeddb-asyncapi';

const db = new IndexedDBAsyncAPI({
  databaseName: 'transactionDemo',
  version: 1,
  stores: [
    {
      name: 'accounts',
      id: { keyPath: 'id', autoIncrement: true },
      indices: [
        { name: 'accountNumber', keyPath: 'accountNumber', options: { unique: true } }
      ]
    },
    {
      name: 'transactions',
      id: { keyPath: 'id', autoIncrement: true },
      indices: [
        { name: 'accountId', keyPath: 'accountId' },
        { name: 'timestamp', keyPath: 'timestamp' }
      ]
    }
  ]
});
```

### Automatic Transactions

Most single operations automatically use transactions:

```typescript
// Each operation is automatically wrapped in a transaction
await db.add('accounts', {
  accountNumber: 'ACC001',
  balance: 1000,
  ownerId: 1
});

await db.update('accounts', 1, {
  balance: 1500
});

await db.delete('accounts', 2);
```

## Transaction Types

### Read-Only Transactions

```typescript
// Read-only transaction (default for queries)
const getAccountSummary = async (accountId: number) => {
  // These operations use read-only transactions
  const account = await db.getByID('accounts', accountId);
  const recentTransactions = await db.getAllFromIndex(
    'transactions',
    'accountId',
    accountId
  );
  
  return {
    account,
    recentTransactions: recentTransactions.slice(-10)
  };
};
```

### Read-Write Transactions

```typescript
// Read-write transaction for modifications
const updateAccountBalance = async (accountId: number, amount: number) => {
  // Get current account
  const account = await db.getByID('accounts', accountId);
  if (!account) throw new Error('Account not found');
  
  // Update balance
  account.balance += amount;
  await db.update('accounts', accountId, account);
  
  // Record transaction
  await db.add('transactions', {
    accountId,
    amount,
    timestamp: new Date(),
    type: amount > 0 ? 'deposit' : 'withdrawal'
  });
};
```

## Manual Transaction Control

### Creating Manual Transactions

```typescript
class TransactionManager {
  constructor(private db: IndexedDBAsyncAPI) {}

  async executeInTransaction<T>(
    storeNames: string[],
    mode: IDBTransactionMode,
    operation: (transaction: IDBTransaction) => Promise<T>
  ): Promise<T> {
    return new Promise((resolve, reject) => {
      const transaction = this.db.db!.transaction(storeNames, mode);
      
      transaction.oncomplete = () => {
        // Transaction completed successfully
      };
      
      transaction.onerror = () => {
        reject(transaction.error);
      };
      
      transaction.onabort = () => {
        reject(new Error('Transaction aborted'));
      };

      // Execute the operation
      operation(transaction)
        .then(resolve)
        .catch(error => {
          transaction.abort();
          reject(error);
        });
    });
  }

  // Transfer money between accounts
  async transferMoney(
    fromAccountId: number,
    toAccountId: number,
    amount: number
  ): Promise<void> {
    if (amount <= 0) {
      throw new Error('Transfer amount must be positive');
    }

    await this.executeInTransaction(
      ['accounts', 'transactions'],
      'readwrite',
      async (transaction) => {
        const accountStore = transaction.objectStore('accounts');
        const transactionStore = transaction.objectStore('transactions');

        // Get both accounts
        const fromAccount = await this.getFromStore(accountStore, fromAccountId);
        const toAccount = await this.getFromStore(accountStore, toAccountId);

        if (!fromAccount || !toAccount) {
          throw new Error('One or both accounts not found');
        }

        if (fromAccount.balance < amount) {
          throw new Error('Insufficient funds');
        }

        // Update balances
        fromAccount.balance -= amount;
        toAccount.balance += amount;

        // Save updated accounts
        await this.putToStore(accountStore, fromAccount);
        await this.putToStore(accountStore, toAccount);

        // Record transactions
        const timestamp = new Date();
        
        await this.addToStore(transactionStore, {
          accountId: fromAccountId,
          amount: -amount,
          timestamp,
          type: 'transfer_out',
          relatedAccountId: toAccountId
        });

        await this.addToStore(transactionStore, {
          accountId: toAccountId,
          amount: amount,
          timestamp,
          type: 'transfer_in',
          relatedAccountId: fromAccountId
        });
      }
    );
  }

  private getFromStore(store: IDBObjectStore, key: any): Promise<any> {
    return new Promise((resolve, reject) => {
      const request = store.get(key);
      request.onsuccess = () => resolve(request.result);
      request.onerror = () => reject(request.error);
    });
  }

  private putToStore(store: IDBObjectStore, value: any): Promise<any> {
    return new Promise((resolve, reject) => {
      const request = store.put(value);
      request.onsuccess = () => resolve(request.result);
      request.onerror = () => reject(request.error);
    });
  }

  private addToStore(store: IDBObjectStore, value: any): Promise<any> {
    return new Promise((resolve, reject) => {
      const request = store.add(value);
      request.onsuccess = () => resolve(request.result);
      request.onerror = () => reject(request.error);
    });
  }
}
```

## Batch Operations

### Bulk Insert with Transaction

```typescript
class BatchOperations {
  constructor(private db: IndexedDBAsyncAPI) {}

  async bulkInsert<T>(storeName: string, records: T[]): Promise<void> {
    const BATCH_SIZE = 1000;
    
    for (let i = 0; i < records.length; i += BATCH_SIZE) {
      const batch = records.slice(i, i + BATCH_SIZE);
      
      await this.insertBatch(storeName, batch);
    }
  }

  private async insertBatch<T>(storeName: string, records: T[]): Promise<void> {
    return new Promise((resolve, reject) => {
      const transaction = this.db.db!.transaction([storeName], 'readwrite');
      const store = transaction.objectStore(storeName);
      
      let completed = 0;
      const total = records.length;

      transaction.oncomplete = () => resolve();
      transaction.onerror = () => reject(transaction.error);

      for (const record of records) {
        const request = store.add(record);
        
        request.onsuccess = () => {
          completed++;
          if (completed === total) {
            // All operations completed
          }
        };
        
        request.onerror = () => {
          transaction.abort();
          reject(request.error);
        };
      }
    });
  }

  // Bulk update with optimistic locking
  async bulkUpdate<T extends { id: any; version: number }>(
    storeName: string,
    updates: Partial<T>[]
  ): Promise<{ succeeded: T[]; failed: Array<{ record: Partial<T>; error: string }> }> {
    const results = {
      succeeded: [] as T[],
      failed: [] as Array<{ record: Partial<T>; error: string }>
    };

    for (const updateData of updates) {
      try {
        const current = await this.db.getByID(storeName, updateData.id);
        
        if (!current) {
          results.failed.push({
            record: updateData,
            error: 'Record not found'
          });
          continue;
        }

        if (current.version !== updateData.version) {
          results.failed.push({
            record: updateData,
            error: 'Version conflict'
          });
          continue;
        }

        const updated = {
          ...current,
          ...updateData,
          version: current.version + 1
        };

        await this.db.update(storeName, updateData.id, updated);
        results.succeeded.push(updated);

      } catch (error) {
        results.failed.push({
          record: updateData,
          error: error instanceof Error ? error.message : 'Unknown error'
        });
      }
    }

    return results;
  }
}
```

## Transaction Scoping

### Scoped Transaction Operations

```typescript
class ScopedTransactions {
  constructor(private db: IndexedDBAsyncAPI) {}

  // Create a scoped transaction context
  async withTransaction<T>(
    storeNames: string[],
    mode: IDBTransactionMode,
    operation: (context: TransactionContext) => Promise<T>
  ): Promise<T> {
    const transaction = this.db.db!.transaction(storeNames, mode);
    const context = new TransactionContext(transaction);

    return new Promise((resolve, reject) => {
      transaction.oncomplete = () => {
        // Transaction completed successfully
      };

      transaction.onerror = () => reject(transaction.error);
      transaction.onabort = () => reject(new Error('Transaction aborted'));

      operation(context)
        .then(resolve)
        .catch(error => {
          transaction.abort();
          reject(error);
        });
    });
  }

  // Example: Complex order processing
  async processOrder(orderData: any): Promise<any> {
    return await this.withTransaction(
      ['orders', 'inventory', 'accounts'],
      'readwrite',
      async (ctx) => {
        // Create order
        const order = await ctx.add('orders', {
          ...orderData,
          status: 'processing',
          createdAt: new Date()
        });

        // Check and update inventory
        for (const item of orderData.items) {
          const inventory = await ctx.get('inventory', item.productId);
          
          if (!inventory || inventory.quantity < item.quantity) {
            throw new Error(`Insufficient inventory for product ${item.productId}`);
          }

          inventory.quantity -= item.quantity;
          await ctx.put('inventory', inventory);
        }

        // Update account balance
        const account = await ctx.get('accounts', orderData.customerId);
        if (account.balance < orderData.total) {
          throw new Error('Insufficient funds');
        }

        account.balance -= orderData.total;
        await ctx.put('accounts', account);

        // Update order status
        order.status = 'completed';
        await ctx.put('orders', order);

        return order;
      }
    );
  }
}

class TransactionContext {
  private stores = new Map<string, IDBObjectStore>();

  constructor(private transaction: IDBTransaction) {}

  private getStore(storeName: string): IDBObjectStore {
    if (!this.stores.has(storeName)) {
      this.stores.set(storeName, this.transaction.objectStore(storeName));
    }
    return this.stores.get(storeName)!;
  }

  async get(storeName: string, key: any): Promise<any> {
    return new Promise((resolve, reject) => {
      const request = this.getStore(storeName).get(key);
      request.onsuccess = () => resolve(request.result);
      request.onerror = () => reject(request.error);
    });
  }

  async add(storeName: string, value: any): Promise<any> {
    return new Promise((resolve, reject) => {
      const request = this.getStore(storeName).add(value);
      request.onsuccess = () => resolve({ ...value, id: request.result });
      request.onerror = () => reject(request.error);
    });
  }

  async put(storeName: string, value: any): Promise<any> {
    return new Promise((resolve, reject) => {
      const request = this.getStore(storeName).put(value);
      request.onsuccess = () => resolve(value);
      request.onerror = () => reject(request.error);
    });
  }

  async delete(storeName: string, key: any): Promise<void> {
    return new Promise((resolve, reject) => {
      const request = this.getStore(storeName).delete(key);
      request.onsuccess = () => resolve();
      request.onerror = () => reject(request.error);
    });
  }

  abort(): void {
    this.transaction.abort();
  }
}
```

## Error Handling in Transactions

### Transaction Error Patterns

```typescript
class TransactionErrorHandler {
  async safeTransaction<T>(
    db: IndexedDBAsyncAPI,
    operation: () => Promise<T>
  ): Promise<{ success: boolean; result?: T; error?: Error }> {
    try {
      const result = await operation();
      return { success: true, result };
    } catch (error) {
      console.error('Transaction failed:', error);
      return { 
        success: false, 
        error: error instanceof Error ? error : new Error('Unknown error')
      };
    }
  }

  // Retry mechanism for transient failures
  async retryTransaction<T>(
    operation: () => Promise<T>,
    maxRetries: number = 3,
    baseDelay: number = 100
  ): Promise<T> {
    let lastError: Error;

    for (let attempt = 0; attempt < maxRetries; attempt++) {
      try {
        return await operation();
      } catch (error) {
        lastError = error instanceof Error ? error : new Error('Unknown error');
        
        // Don't retry for certain types of errors
        if (this.isNonRetryableError(lastError)) {
          throw lastError;
        }

        if (attempt < maxRetries - 1) {
          const delay = baseDelay * Math.pow(2, attempt);
          await this.sleep(delay);
        }
      }
    }

    throw lastError!;
  }

  private isNonRetryableError(error: Error): boolean {
    const nonRetryablePatterns = [
      'insufficient funds',
      'not found',
      'validation error',
      'constraint violation'
    ];

    return nonRetryablePatterns.some(pattern =>
      error.message.toLowerCase().includes(pattern)
    );
  }

  private sleep(ms: number): Promise<void> {
    return new Promise(resolve => setTimeout(resolve, ms));
  }

  // Rollback compensation patterns
  async compensatingTransaction(
    operations: Array<{
      forward: () => Promise<any>;
      compensate: () => Promise<any>;
    }>
  ): Promise<void> {
    const completed: Array<() => Promise<any>> = [];

    try {
      for (const op of operations) {
        await op.forward();
        completed.push(op.compensate);
      }
    } catch (error) {
      // Rollback completed operations in reverse order
      for (let i = completed.length - 1; i >= 0; i--) {
        try {
          await completed[i]();
        } catch (rollbackError) {
          console.error('Rollback failed:', rollbackError);
        }
      }
      throw error;
    }
  }
}
```

## Performance Optimization

### Transaction Batching

```typescript
class TransactionOptimizer {
  private pendingOperations: Array<{
    storeName: string;
    operation: 'add' | 'put' | 'delete';
    data: any;
    resolve: (value: any) => void;
    reject: (error: any) => void;
  }> = [];

  private batchTimeout?: number;
  private readonly BATCH_SIZE = 100;
  private readonly BATCH_DELAY = 10; // milliseconds

  constructor(private db: IndexedDBAsyncAPI) {}

  // Batched add operation
  async batchAdd<T>(storeName: string, data: T): Promise<any> {
    return new Promise((resolve, reject) => {
      this.pendingOperations.push({
        storeName,
        operation: 'add',
        data,
        resolve,
        reject
      });

      this.scheduleBatchProcessing();
    });
  }

  private scheduleBatchProcessing(): void {
    // Process immediately if batch is full
    if (this.pendingOperations.length >= this.BATCH_SIZE) {
      this.processBatch();
      return;
    }

    // Schedule processing after delay
    if (!this.batchTimeout) {
      this.batchTimeout = window.setTimeout(() => {
        this.processBatch();
      }, this.BATCH_DELAY);
    }
  }

  private async processBatch(): Promise<void> {
    if (this.batchTimeout) {
      clearTimeout(this.batchTimeout);
      this.batchTimeout = undefined;
    }

    if (this.pendingOperations.length === 0) return;

    const operations = [...this.pendingOperations];
    this.pendingOperations = [];

    // Group operations by store
    const operationsByStore = new Map<string, typeof operations>();
    
    for (const op of operations) {
      if (!operationsByStore.has(op.storeName)) {
        operationsByStore.set(op.storeName, []);
      }
      operationsByStore.get(op.storeName)!.push(op);
    }

    // Process each store's operations in a single transaction
    for (const [storeName, storeOps] of operationsByStore) {
      try {
        await this.processStoreOperations(storeName, storeOps);
      } catch (error) {
        // Reject all operations for this store
        storeOps.forEach(op => op.reject(error));
      }
    }
  }

  private async processStoreOperations(
    storeName: string,
    operations: Array<any>
  ): Promise<void> {
    return new Promise((resolve, reject) => {
      const transaction = this.db.db!.transaction([storeName], 'readwrite');
      const store = transaction.objectStore(storeName);

      let completed = 0;
      const total = operations.length;

      transaction.oncomplete = () => resolve();
      transaction.onerror = () => reject(transaction.error);

      for (const op of operations) {
        let request: IDBRequest;

        switch (op.operation) {
          case 'add':
            request = store.add(op.data);
            break;
          case 'put':
            request = store.put(op.data);
            break;
          case 'delete':
            request = store.delete(op.data);
            break;
          default:
            op.reject(new Error(`Unknown operation: ${op.operation}`));
            continue;
        }

        request.onsuccess = () => {
          op.resolve(request.result);
          completed++;
        };

        request.onerror = () => {
          op.reject(request.error);
          completed++;
        };
      }
    });
  }

  // Flush any pending operations
  async flush(): Promise<void> {
    if (this.pendingOperations.length > 0) {
      await this.processBatch();
    }
  }
}
```

## Advanced Patterns

### Transaction Coordinator

```typescript
class TransactionCoordinator {
  private activeTransactions = new Map<string, IDBTransaction>();

  constructor(private db: IndexedDBAsyncAPI) {}

  // Distributed transaction pattern
  async coordinatedTransaction(
    operations: Array<{
      id: string;
      storeNames: string[];
      operation: (transaction: IDBTransaction) => Promise<any>;
    }>
  ): Promise<any[]> {
    const results: any[] = [];
    const transactions: IDBTransaction[] = [];

    try {
      // Phase 1: Prepare all transactions
      for (const op of operations) {
        const transaction = this.db.db!.transaction(op.storeNames, 'readwrite');
        transactions.push(transaction);
        this.activeTransactions.set(op.id, transaction);
      }

      // Phase 2: Execute operations
      const promises = operations.map(async (op, index) => {
        return await op.operation(transactions[index]);
      });

      const operationResults = await Promise.all(promises);
      results.push(...operationResults);

      // Phase 3: Commit all transactions
      await Promise.all(
        transactions.map(transaction => this.commitTransaction(transaction))
      );

      return results;

    } catch (error) {
      // Abort all transactions
      transactions.forEach(transaction => {
        try {
          transaction.abort();
        } catch (abortError) {
          console.error('Failed to abort transaction:', abortError);
        }
      });

      throw error;

    } finally {
      // Clean up
      operations.forEach(op => {
        this.activeTransactions.delete(op.id);
      });
    }
  }

  private commitTransaction(transaction: IDBTransaction): Promise<void> {
    return new Promise((resolve, reject) => {
      transaction.oncomplete = () => resolve();
      transaction.onerror = () => reject(transaction.error);
      transaction.onabort = () => reject(new Error('Transaction aborted'));
    });
  }

  // Get active transaction for debugging
  getActiveTransaction(id: string): IDBTransaction | undefined {
    return this.activeTransactions.get(id);
  }

  // Check if any transactions are active
  hasActiveTransactions(): boolean {
    return this.activeTransactions.size > 0;
  }
}
```

### Transaction Hooks

```typescript
interface TransactionHooks {
  beforeTransaction?: (storeNames: string[], mode: IDBTransactionMode) => Promise<void>;
  afterTransaction?: (storeNames: string[], mode: IDBTransactionMode) => Promise<void>;
  onError?: (error: Error, storeNames: string[], mode: IDBTransactionMode) => Promise<void>;
}

class HookedTransactionManager {
  constructor(
    private db: IndexedDBAsyncAPI,
    private hooks: TransactionHooks = {}
  ) {}

  async executeWithHooks<T>(
    storeNames: string[],
    mode: IDBTransactionMode,
    operation: (transaction: IDBTransaction) => Promise<T>
  ): Promise<T> {
    try {
      // Before hook
      if (this.hooks.beforeTransaction) {
        await this.hooks.beforeTransaction(storeNames, mode);
      }

      // Execute transaction
      const result = await this.executeTransaction(storeNames, mode, operation);

      // After hook
      if (this.hooks.afterTransaction) {
        await this.hooks.afterTransaction(storeNames, mode);
      }

      return result;

    } catch (error) {
      // Error hook
      if (this.hooks.onError) {
        await this.hooks.onError(
          error instanceof Error ? error : new Error('Unknown error'),
          storeNames,
          mode
        );
      }

      throw error;
    }
  }

  private executeTransaction<T>(
    storeNames: string[],
    mode: IDBTransactionMode,
    operation: (transaction: IDBTransaction) => Promise<T>
  ): Promise<T> {
    return new Promise((resolve, reject) => {
      const transaction = this.db.db!.transaction(storeNames, mode);

      transaction.oncomplete = () => {
        // Transaction completed
      };

      transaction.onerror = () => reject(transaction.error);
      transaction.onabort = () => reject(new Error('Transaction aborted'));

      operation(transaction)
        .then(resolve)
        .catch(error => {
          transaction.abort();
          reject(error);
        });
    });
  }
}

// Usage with logging hooks
const transactionManager = new HookedTransactionManager(db, {
  beforeTransaction: async (storeNames, mode) => {
    console.log(`Starting transaction: ${storeNames.join(', ')} (${mode})`);
  },
  afterTransaction: async (storeNames, mode) => {
    console.log(`Completed transaction: ${storeNames.join(', ')} (${mode})`);
  },
  onError: async (error, storeNames, mode) => {
    console.error(`Transaction failed: ${storeNames.join(', ')} (${mode})`, error);
  }
});
```

---

*For related topics, see [Error Handling](Error-Handling), [Performance Optimization](Performance-Optimization), and [CRUD Operations](CRUD-Operations).*
