# React Integration

Complete guide for integrating React IndexedDB AsyncAPI with React applications. Learn patterns, hooks, and best practices for building data-driven React apps.

## React Hooks for IndexedDB

### Basic useIndexedDB Hook

```typescript
import { useState, useEffect, useCallback } from 'react';
import IndexedDBAsyncAPI, { SchemaUpgradeCallback } from 'react-indexeddb-asyncapi';

interface UseIndexedDBResult {
  db: IndexedDBAsyncAPI | null;
  isReady: boolean;
  isLoading: boolean;
  error: string | null;
  reload: () => void;
}

export const useIndexedDB = (
  dbName: string,
  schema: SchemaUpgradeCallback,
  version?: number
): UseIndexedDBResult => {
  const [db, setDb] = useState<IndexedDBAsyncAPI | null>(null);
  const [isReady, setIsReady] = useState(false);
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  const initializeDB = useCallback(async () => {
    try {
      setIsLoading(true);
      setError(null);
      
      const dbInstance = new IndexedDBAsyncAPI(dbName, schema, version);
      await dbInstance.open();
      
      setDb(dbInstance);
      setIsReady(true);
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Failed to initialize database');
      setIsReady(false);
    } finally {
      setIsLoading(false);
    }
  }, [dbName, schema, version]);

  const reload = useCallback(() => {
    setIsReady(false);
    setDb(null);
    initializeDB();
  }, [initializeDB]);

  useEffect(() => {
    initializeDB();
  }, [initializeDB]);

  return { db, isReady, isLoading, error, reload };
};
```

### Advanced Data Management Hook

```typescript
import { useState, useEffect, useCallback } from 'react';

interface UseDataStoreOptions<T> {
  storeName: string;
  db: IndexedDBAsyncAPI | null;
  autoLoad?: boolean;
  dependencies?: any[];
}

interface UseDataStoreResult<T> {
  data: T[];
  isLoading: boolean;
  error: string | null;
  add: (item: Omit<T, 'id'>) => Promise<number>;
  update: (id: number, updates: Partial<T>) => Promise<void>;
  remove: (id: number) => Promise<void>;
  get: (id: number) => Promise<T | undefined>;
  reload: () => Promise<void>;
  clear: () => Promise<void>;
}

export const useDataStore = <T extends { id?: number }>({
  storeName,
  db,
  autoLoad = true,
  dependencies = []
}: UseDataStoreOptions<T>): UseDataStoreResult<T> => {
  const [data, setData] = useState<T[]>([]);
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  const withErrorHandling = useCallback(async <R>(
    operation: () => Promise<R>,
    errorMessage = 'Operation failed'
  ): Promise<R | null> => {
    try {
      setError(null);
      return await operation();
    } catch (err) {
      const message = err instanceof Error ? err.message : errorMessage;
      setError(message);
      console.error(message, err);
      return null;
    }
  }, []);

  const loadData = useCallback(async () => {
    if (!db) return;

    setIsLoading(true);
    const result = await withErrorHandling(async () => {
      const store = db.query(storeName, 'readonly');
      return await (store as any).getAll();
    }, 'Failed to load data');

    if (result) {
      setData(result);
    }
    setIsLoading(false);
  }, [db, storeName, withErrorHandling]);

  const add = useCallback(async (item: Omit<T, 'id'>): Promise<number> => {
    if (!db) throw new Error('Database not ready');

    const result = await withErrorHandling(async () => {
      const store = db.query(storeName);
      const id = await (store as any).add({
        ...item,
        createdAt: new Date()
      });
      await loadData(); // Refresh data
      return id;
    }, 'Failed to add item');

    return result || 0;
  }, [db, storeName, withErrorHandling, loadData]);

  const update = useCallback(async (id: number, updates: Partial<T>): Promise<void> => {
    if (!db) throw new Error('Database not ready');

    await withErrorHandling(async () => {
      const store = db.query(storeName);
      const existing = await (store as any).get(id);
      
      if (!existing) {
        throw new Error('Item not found');
      }

      await (store as any).put({
        ...existing,
        ...updates,
        updatedAt: new Date()
      });
      
      await loadData(); // Refresh data
    }, 'Failed to update item');
  }, [db, storeName, withErrorHandling, loadData]);

  const remove = useCallback(async (id: number): Promise<void> => {
    if (!db) throw new Error('Database not ready');

    await withErrorHandling(async () => {
      const store = db.query(storeName);
      await (store as any).delete(id);
      await loadData(); // Refresh data
    }, 'Failed to remove item');
  }, [db, storeName, withErrorHandling, loadData]);

  const get = useCallback(async (id: number): Promise<T | undefined> => {
    if (!db) return undefined;

    return await withErrorHandling(async () => {
      const store = db.query(storeName, 'readonly');
      return await (store as any).get(id);
    }, 'Failed to get item');
  }, [db, storeName, withErrorHandling]);

  const reload = useCallback(async () => {
    await loadData();
  }, [loadData]);

  const clear = useCallback(async (): Promise<void> => {
    if (!db) throw new Error('Database not ready');

    await withErrorHandling(async () => {
      const store = db.query(storeName);
      await (store as any).clear();
      setData([]);
    }, 'Failed to clear data');
  }, [db, storeName, withErrorHandling]);

  useEffect(() => {
    if (autoLoad && db) {
      loadData();
    }
  }, [autoLoad, db, loadData, ...dependencies]);

  return {
    data,
    isLoading,
    error,
    add,
    update,
    remove,
    get,
    reload,
    clear
  };
};
```

## React Context for Global Database State

### Database Context Provider

```typescript
import React, { createContext, useContext, ReactNode } from 'react';
import { UseIndexedDBResult, useIndexedDB } from './useIndexedDB';

// Define your app's schema
const appSchema = (db: IDBDatabase) => {
  if (!db.objectStoreNames.contains('users')) {
    const userStore = db.createObjectStore('users', { keyPath: 'id', autoIncrement: true });
    userStore.createIndex('email', 'email', { unique: true });
    userStore.createIndex('isActive', 'isActive');
  }

  if (!db.objectStoreNames.contains('posts')) {
    const postStore = db.createObjectStore('posts', { keyPath: 'id', autoIncrement: true });
    postStore.createIndex('userId', 'userId');
    postStore.createIndex('createdAt', 'createdAt');
  }

  if (!db.objectStoreNames.contains('settings')) {
    db.createObjectStore('settings', { keyPath: 'key' });
  }
};

interface DatabaseContextType extends UseIndexedDBResult {
  // Add any additional database-related state or methods
}

const DatabaseContext = createContext<DatabaseContextType | null>(null);

interface DatabaseProviderProps {
  children: ReactNode;
  dbName?: string;
  version?: number;
}

export const DatabaseProvider: React.FC<DatabaseProviderProps> = ({
  children,
  dbName = 'my-app-db',
  version = 1
}) => {
  const dbState = useIndexedDB(dbName, appSchema, version);

  return (
    <DatabaseContext.Provider value={dbState}>
      {children}
    </DatabaseContext.Provider>
  );
};

export const useDatabase = (): DatabaseContextType => {
  const context = useContext(DatabaseContext);
  if (!context) {
    throw new Error('useDatabase must be used within a DatabaseProvider');
  }
  return context;
};
```

### App Setup with Database Provider

```typescript
import React from 'react';
import { DatabaseProvider } from './contexts/DatabaseContext';
import { LoadingSpinner } from './components/LoadingSpinner';
import { ErrorBoundary } from './components/ErrorBoundary';
import { App } from './App';

const AppWithDatabase: React.FC = () => {
  return (
    <ErrorBoundary>
      <DatabaseProvider>
        <DatabaseLoader />
      </DatabaseProvider>
    </ErrorBoundary>
  );
};

const DatabaseLoader: React.FC = () => {
  const { isReady, isLoading, error } = useDatabase();

  if (error) {
    return (
      <div className="error-container">
        <h2>Database Error</h2>
        <p>{error}</p>
        <button onClick={() => window.location.reload()}>
          Reload Application
        </button>
      </div>
    );
  }

  if (isLoading || !isReady) {
    return <LoadingSpinner message="Initializing database..." />;
  }

  return <App />;
};

export default AppWithDatabase;
```

## Component Patterns

### Data List Component with CRUD

```typescript
import React, { useState } from 'react';
import { useDatabase } from '../contexts/DatabaseContext';
import { useDataStore } from '../hooks/useDataStore';

interface User {
  id?: number;
  name: string;
  email: string;
  isActive: boolean;
  createdAt?: Date;
}

const UserList: React.FC = () => {
  const { db } = useDatabase();
  const [showForm, setShowForm] = useState(false);
  const [editingUser, setEditingUser] = useState<User | null>(null);

  const {
    data: users,
    isLoading,
    error,
    add,
    update,
    remove
  } = useDataStore<User>({
    storeName: 'users',
    db
  });

  const handleSubmit = async (userData: Omit<User, 'id'>) => {
    try {
      if (editingUser?.id) {
        await update(editingUser.id, userData);
      } else {
        await add(userData);
      }
      setShowForm(false);
      setEditingUser(null);
    } catch (err) {
      console.error('Failed to save user:', err);
    }
  };

  const handleEdit = (user: User) => {
    setEditingUser(user);
    setShowForm(true);
  };

  const handleDelete = async (id: number) => {
    if (window.confirm('Are you sure you want to delete this user?')) {
      await remove(id);
    }
  };

  if (error) {
    return <div className="error">Error: {error}</div>;
  }

  return (
    <div className="user-list">
      <div className="header">
        <h2>Users ({users.length})</h2>
        <button 
          onClick={() => setShowForm(true)}
          className="btn-primary"
        >
          Add User
        </button>
      </div>

      {isLoading ? (
        <div className="loading">Loading users...</div>
      ) : (
        <div className="user-grid">
          {users.map(user => (
            <UserCard
              key={user.id}
              user={user}
              onEdit={() => handleEdit(user)}
              onDelete={() => user.id && handleDelete(user.id)}
            />
          ))}
        </div>
      )}

      {showForm && (
        <UserForm
          user={editingUser}
          onSubmit={handleSubmit}
          onCancel={() => {
            setShowForm(false);
            setEditingUser(null);
          }}
        />
      )}
    </div>
  );
};

interface UserCardProps {
  user: User;
  onEdit: () => void;
  onDelete: () => void;
}

const UserCard: React.FC<UserCardProps> = ({ user, onEdit, onDelete }) => {
  return (
    <div className={`user-card ${user.isActive ? 'active' : 'inactive'}`}>
      <div className="user-info">
        <h3>{user.name}</h3>
        <p>{user.email}</p>
        <span className={`status ${user.isActive ? 'active' : 'inactive'}`}>
          {user.isActive ? 'Active' : 'Inactive'}
        </span>
      </div>
      <div className="user-actions">
        <button onClick={onEdit} className="btn-secondary">
          Edit
        </button>
        <button onClick={onDelete} className="btn-danger">
          Delete
        </button>
      </div>
    </div>
  );
};
```

### Form Component with Validation

```typescript
import React, { useState, useEffect } from 'react';

interface UserFormProps {
  user?: User | null;
  onSubmit: (user: Omit<User, 'id'>) => Promise<void>;
  onCancel: () => void;
}

const UserForm: React.FC<UserFormProps> = ({ user, onSubmit, onCancel }) => {
  const [formData, setFormData] = useState({
    name: '',
    email: '',
    isActive: true
  });
  const [errors, setErrors] = useState<Record<string, string>>({});
  const [isSubmitting, setIsSubmitting] = useState(false);

  useEffect(() => {
    if (user) {
      setFormData({
        name: user.name,
        email: user.email,
        isActive: user.isActive
      });
    }
  }, [user]);

  const validateForm = (): boolean => {
    const newErrors: Record<string, string> = {};

    if (!formData.name.trim()) {
      newErrors.name = 'Name is required';
    } else if (formData.name.length < 2) {
      newErrors.name = 'Name must be at least 2 characters';
    }

    if (!formData.email.trim()) {
      newErrors.email = 'Email is required';
    } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(formData.email)) {
      newErrors.email = 'Please enter a valid email';
    }

    setErrors(newErrors);
    return Object.keys(newErrors).length === 0;
  };

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    
    if (!validateForm()) {
      return;
    }

    setIsSubmitting(true);
    try {
      await onSubmit(formData);
    } catch (err) {
      console.error('Form submission error:', err);
    } finally {
      setIsSubmitting(false);
    }
  };

  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    const { name, value, type, checked } = e.target;
    setFormData(prev => ({
      ...prev,
      [name]: type === 'checkbox' ? checked : value
    }));

    // Clear error when user starts typing
    if (errors[name]) {
      setErrors(prev => ({ ...prev, [name]: '' }));
    }
  };

  return (
    <div className="modal-overlay">
      <div className="modal">
        <div className="modal-header">
          <h3>{user ? 'Edit User' : 'Add New User'}</h3>
          <button onClick={onCancel} className="close-btn">×</button>
        </div>

        <form onSubmit={handleSubmit} className="user-form">
          <div className="form-group">
            <label htmlFor="name">Name</label>
            <input
              id="name"
              name="name"
              type="text"
              value={formData.name}
              onChange={handleChange}
              className={errors.name ? 'error' : ''}
              disabled={isSubmitting}
            />
            {errors.name && <span className="error-text">{errors.name}</span>}
          </div>

          <div className="form-group">
            <label htmlFor="email">Email</label>
            <input
              id="email"
              name="email"
              type="email"
              value={formData.email}
              onChange={handleChange}
              className={errors.email ? 'error' : ''}
              disabled={isSubmitting}
            />
            {errors.email && <span className="error-text">{errors.email}</span>}
          </div>

          <div className="form-group">
            <label className="checkbox-label">
              <input
                name="isActive"
                type="checkbox"
                checked={formData.isActive}
                onChange={handleChange}
                disabled={isSubmitting}
              />
              Active User
            </label>
          </div>

          <div className="form-actions">
            <button 
              type="button" 
              onClick={onCancel}
              className="btn-secondary"
              disabled={isSubmitting}
            >
              Cancel
            </button>
            <button 
              type="submit" 
              className="btn-primary"
              disabled={isSubmitting}
            >
              {isSubmitting ? 'Saving...' : (user ? 'Update' : 'Add')}
            </button>
          </div>
        </form>
      </div>
    </div>
  );
};
```

## Advanced Patterns

### Search and Filter Component

```typescript
import React, { useState, useEffect, useMemo } from 'react';
import { useDatabase } from '../contexts/DatabaseContext';

interface SearchFiltersProps {
  onResults: (users: User[]) => void;
}

const SearchFilters: React.FC<SearchFiltersProps> = ({ onResults }) => {
  const { db } = useDatabase();
  const [searchTerm, setSearchTerm] = useState('');
  const [statusFilter, setStatusFilter] = useState<'all' | 'active' | 'inactive'>('all');
  const [allUsers, setAllUsers] = useState<User[]>([]);
  const [isSearching, setIsSearching] = useState(false);

  // Load all users on component mount
  useEffect(() => {
    const loadUsers = async () => {
      if (!db) return;

      try {
        const store = db.query('users', 'readonly');
        const users = await (store as any).getAll();
        setAllUsers(users);
      } catch (err) {
        console.error('Failed to load users:', err);
      }
    };

    loadUsers();
  }, [db]);

  // Filter users based on search term and status
  const filteredUsers = useMemo(() => {
    let filtered = allUsers;

    // Filter by search term
    if (searchTerm.trim()) {
      const searchLower = searchTerm.toLowerCase();
      filtered = filtered.filter(user => 
        user.name.toLowerCase().includes(searchLower) ||
        user.email.toLowerCase().includes(searchLower)
      );
    }

    // Filter by status
    if (statusFilter !== 'all') {
      const isActive = statusFilter === 'active';
      filtered = filtered.filter(user => user.isActive === isActive);
    }

    return filtered;
  }, [allUsers, searchTerm, statusFilter]);

  // Update parent component when filters change
  useEffect(() => {
    onResults(filteredUsers);
  }, [filteredUsers, onResults]);

  // Advanced search using database indexes
  const performAdvancedSearch = async (term: string) => {
    if (!db || !term.trim()) return;

    setIsSearching(true);
    try {
      const store = db.query('users', 'readonly');
      
      // Search by email index if term looks like email
      if (term.includes('@')) {
        const user = await (store as any).index('email').get(term);
        onResults(user ? [user] : []);
        return;
      }

      // For other searches, fall back to client-side filtering
      onResults(filteredUsers);
    } catch (err) {
      console.error('Search failed:', err);
    } finally {
      setIsSearching(false);
    }
  };

  const handleSearchSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    performAdvancedSearch(searchTerm);
  };

  return (
    <div className="search-filters">
      <form onSubmit={handleSearchSubmit} className="search-form">
        <div className="search-input-group">
          <input
            type="text"
            placeholder="Search by name or email..."
            value={searchTerm}
            onChange={(e) => setSearchTerm(e.target.value)}
            className="search-input"
          />
          <button 
            type="submit" 
            className="search-btn"
            disabled={isSearching}
          >
            {isSearching ? '...' : '🔍'}
          </button>
        </div>
      </form>

      <div className="filter-group">
        <label>Status:</label>
        <select
          value={statusFilter}
          onChange={(e) => setStatusFilter(e.target.value as any)}
          className="status-filter"
        >
          <option value="all">All Users</option>
          <option value="active">Active Only</option>
          <option value="inactive">Inactive Only</option>
        </select>
      </div>

      <div className="results-info">
        {filteredUsers.length} user(s) found
        {searchTerm && ` for "${searchTerm}"`}
      </div>
    </div>
  );
};
```

### Data Export/Import Components

```typescript
import React, { useState } from 'react';
import { useDatabase } from '../contexts/DatabaseContext';

const DataManagement: React.FC = () => {
  const { db } = useDatabase();
  const [isExporting, setIsExporting] = useState(false);
  const [isImporting, setIsImporting] = useState(false);
  const [importFile, setImportFile] = useState<File | null>(null);

  const handleExport = async () => {
    if (!db) return;

    setIsExporting(true);
    try {
      const data = await db.export();
      const blob = new Blob([data], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      
      const link = document.createElement('a');
      link.href = url;
      link.download = `database-backup-${new Date().toISOString().split('T')[0]}.json`;
      document.body.appendChild(link);
      link.click();
      document.body.removeChild(link);
      
      URL.revokeObjectURL(url);
    } catch (err) {
      console.error('Export failed:', err);
      alert('Export failed. Please try again.');
    } finally {
      setIsExporting(false);
    }
  };

  const handleImport = async () => {
    if (!db || !importFile) return;

    setIsImporting(true);
    try {
      const text = await importFile.text();
      const keyPaths = {
        'users': 'id',
        'posts': 'id',
        'settings': 'key'
      };
      
      await db.import(text, keyPaths);
      alert('Data imported successfully!');
      setImportFile(null);
      
      // Refresh the page to show imported data
      window.location.reload();
    } catch (err) {
      console.error('Import failed:', err);
      alert('Import failed. Please check the file format.');
    } finally {
      setIsImporting(false);
    }
  };

  const handleFileChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    const file = e.target.files?.[0];
    setImportFile(file || null);
  };

  return (
    <div className="data-management">
      <h3>Data Management</h3>
      
      <div className="export-section">
        <h4>Export Data</h4>
        <p>Download a backup of all your data</p>
        <button 
          onClick={handleExport}
          disabled={isExporting || !db}
          className="btn-primary"
        >
          {isExporting ? 'Exporting...' : 'Export Database'}
        </button>
      </div>

      <div className="import-section">
        <h4>Import Data</h4>
        <p>Upload a database backup file</p>
        <input
          type="file"
          accept=".json"
          onChange={handleFileChange}
          disabled={isImporting}
        />
        {importFile && (
          <div className="import-info">
            <p>Selected: {importFile.name}</p>
            <button 
              onClick={handleImport}
              disabled={isImporting}
              className="btn-primary"
            >
              {isImporting ? 'Importing...' : 'Import Data'}
            </button>
          </div>
        )}
      </div>
    </div>
  );
};
```

## Error Boundaries and Error Handling

### Database Error Boundary

```typescript
import React, { Component, ReactNode } from 'react';

interface Props {
  children: ReactNode;
  fallback?: ReactNode;
}

interface State {
  hasError: boolean;
  error?: Error;
}

export class DatabaseErrorBoundary extends Component<Props, State> {
  constructor(props: Props) {
    super(props);
    this.state = { hasError: false };
  }

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, errorInfo: React.ErrorInfo) {
    console.error('Database Error Boundary caught an error:', error, errorInfo);
    
    // Log to error reporting service
    // logErrorToService(error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return this.props.fallback || (
        <div className="error-boundary">
          <h2>Database Error</h2>
          <p>Something went wrong with the database connection.</p>
          <details>
            <summary>Error Details</summary>
            <pre>{this.state.error?.message}</pre>
          </details>
          <button onClick={() => window.location.reload()}>
            Reload Application
          </button>
        </div>
      );
    }

    return this.props.children;
  }
}
```

### Error Toast Component

```typescript
import React, { createContext, useContext, useState, ReactNode } from 'react';

interface ErrorToast {
  id: string;
  message: string;
  type: 'error' | 'warning' | 'info';
}

interface ErrorContextType {
  showError: (message: string, type?: ErrorToast['type']) => void;
  hideError: (id: string) => void;
}

const ErrorContext = createContext<ErrorContextType | null>(null);

export const ErrorProvider: React.FC<{ children: ReactNode }> = ({ children }) => {
  const [errors, setErrors] = useState<ErrorToast[]>([]);

  const showError = (message: string, type: ErrorToast['type'] = 'error') => {
    const id = Date.now().toString();
    const newError = { id, message, type };
    
    setErrors(prev => [...prev, newError]);
    
    // Auto-hide after 5 seconds
    setTimeout(() => {
      hideError(id);
    }, 5000);
  };

  const hideError = (id: string) => {
    setErrors(prev => prev.filter(error => error.id !== id));
  };

  return (
    <ErrorContext.Provider value={{ showError, hideError }}>
      {children}
      <ErrorToastContainer errors={errors} onHide={hideError} />
    </ErrorContext.Provider>
  );
};

export const useError = () => {
  const context = useContext(ErrorContext);
  if (!context) {
    throw new Error('useError must be used within ErrorProvider');
  }
  return context;
};

const ErrorToastContainer: React.FC<{
  errors: ErrorToast[];
  onHide: (id: string) => void;
}> = ({ errors, onHide }) => {
  if (errors.length === 0) return null;

  return (
    <div className="error-toast-container">
      {errors.map(error => (
        <div 
          key={error.id}
          className={`error-toast ${error.type}`}
        >
          <span>{error.message}</span>
          <button onClick={() => onHide(error.id)}>×</button>
        </div>
      ))}
    </div>
  );
};
```

This React integration guide provides comprehensive patterns for building robust, data-driven React applications with IndexedDB. The hooks and components shown here handle common scenarios while maintaining good separation of concerns and error handling.

For more specific use cases, see:
- [Complete Examples](Complete-Examples) for full application examples
- [CRUD Operations](CRUD-Operations) for data manipulation patterns
- [Troubleshooting](Troubleshooting) for common React integration issues
