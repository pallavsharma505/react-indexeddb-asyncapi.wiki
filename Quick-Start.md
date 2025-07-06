# Quick Start

Get up and running with React IndexedDB AsyncAPI in just a few minutes! This guide will show you the basics of creating a database, storing data, and retrieving it.

## Your First Database

Let's create a simple user database to demonstrate the core concepts:

### Step 1: Import the Library

```typescript
import IndexedDBAsyncAPI from 'react-indexeddb-asyncapi';
```

### Step 2: Define Your Schema

The schema function runs when the database is created or upgraded:

```typescript
const schema = (db: IDBDatabase) => {
  // Create a 'users' object store
  if (!db.objectStoreNames.contains('users')) {
    const userStore = db.createObjectStore('users', { 
      keyPath: 'id', 
      autoIncrement: true 
    });
    
    // Add indexes for efficient querying
    userStore.createIndex('email', 'email', { unique: true });
    userStore.createIndex('name', 'name');
  }
};
```

### Step 3: Initialize and Open Database

```typescript
// Create database instance
const dbAPI = new IndexedDBAsyncAPI('my-app-db', schema, 1);

// Open the database
await dbAPI.open();
console.log('Database opened successfully!');
```

### Step 4: Perform Basic Operations

```typescript
// Get a reference to the users store
const userStore = dbAPI.query('users');

// Add a new user
const userId = await userStore.add({
  name: 'John Doe',
  email: 'john@example.com',
  age: 30,
  isActive: true
});

console.log('User added with ID:', userId);

// Retrieve the user
const user = await userStore.get(userId);
console.log('Retrieved user:', user);

// Update the user
await userStore.put({
  id: userId,
  name: 'John Smith',
  email: 'john.smith@example.com',
  age: 31,
  isActive: true
});

// Get all users
const allUsers = await userStore.getAll();
console.log('All users:', allUsers);
```

## Complete Minimal Example

Here's a complete working example you can copy and run:

```typescript
import IndexedDBAsyncAPI from 'react-indexeddb-asyncapi';

// Define the database schema
const schema = (db: IDBDatabase) => {
  if (!db.objectStoreNames.contains('todos')) {
    const todoStore = db.createObjectStore('todos', { 
      keyPath: 'id', 
      autoIncrement: true 
    });
    todoStore.createIndex('completed', 'completed');
    todoStore.createIndex('priority', 'priority');
  }
};

// Main function
async function quickStartExample() {
  try {
    // Initialize and open database
    const dbAPI = new IndexedDBAsyncAPI('quickstart-db', schema, 1);
    await dbAPI.open();
    
    // Get store reference
    const todoStore = dbAPI.query('todos');
    
    // Add some todos
    const todo1Id = await todoStore.add({
      title: 'Learn IndexedDB',
      completed: false,
      priority: 'high',
      createdAt: new Date()
    });
    
    const todo2Id = await todoStore.add({
      title: 'Build awesome app',
      completed: false,
      priority: 'medium',
      createdAt: new Date()
    });
    
    console.log('Added todos with IDs:', todo1Id, todo2Id);
    
    // Retrieve and display todos
    const allTodos = await todoStore.getAll();
    console.log('All todos:', allTodos);
    
    // Mark first todo as completed
    const firstTodo = await todoStore.get(todo1Id);
    await todoStore.put({
      ...firstTodo,
      completed: true
    });
    
    // Query by index
    const completedTodos = await todoStore.index('completed').getAll(true);
    console.log('Completed todos:', completedTodos);
    
  } catch (error) {
    console.error('Database operation failed:', error);
  }
}

// Run the example
quickStartExample();
```

## React Component Example

Here's how to use it in a React component:

```typescript
import React, { useState, useEffect } from 'react';
import IndexedDBAsyncAPI from 'react-indexeddb-asyncapi';

interface Todo {
  id?: number;
  title: string;
  completed: boolean;
}

const TodoApp: React.FC = () => {
  const [dbAPI, setDbAPI] = useState<IndexedDBAsyncAPI | null>(null);
  const [todos, setTodos] = useState<Todo[]>([]);
  const [newTodoTitle, setNewTodoTitle] = useState('');

  // Initialize database
  useEffect(() => {
    const initDB = async () => {
      const schema = (db: IDBDatabase) => {
        if (!db.objectStoreNames.contains('todos')) {
          db.createObjectStore('todos', { keyPath: 'id', autoIncrement: true });
        }
      };

      const db = new IndexedDBAsyncAPI('todo-app', schema, 1);
      await db.open();
      setDbAPI(db);
      
      // Load existing todos
      const todoStore = db.query('todos');
      const existingTodos = await todoStore.getAll();
      setTodos(existingTodos);
    };

    initDB().catch(console.error);
  }, []);

  // Add new todo
  const addTodo = async () => {
    if (!dbAPI || !newTodoTitle.trim()) return;

    const todoStore = dbAPI.query('todos');
    const newTodo = {
      title: newTodoTitle.trim(),
      completed: false
    };

    const id = await todoStore.add(newTodo);
    setTodos([...todos, { ...newTodo, id }]);
    setNewTodoTitle('');
  };

  // Toggle todo completion
  const toggleTodo = async (id: number) => {
    if (!dbAPI) return;

    const todoStore = dbAPI.query('todos');
    const todo = todos.find(t => t.id === id);
    if (todo) {
      const updatedTodo = { ...todo, completed: !todo.completed };
      await todoStore.put(updatedTodo);
      setTodos(todos.map(t => t.id === id ? updatedTodo : t));
    }
  };

  // Delete todo
  const deleteTodo = async (id: number) => {
    if (!dbAPI) return;

    const todoStore = dbAPI.query('todos');
    await todoStore.delete(id);
    setTodos(todos.filter(t => t.id !== id));
  };

  if (!dbAPI) {
    return <div>Loading database...</div>;
  }

  return (
    <div>
      <h1>Todo App</h1>
      
      <div>
        <input
          type="text"
          value={newTodoTitle}
          onChange={(e) => setNewTodoTitle(e.target.value)}
          placeholder="Add new todo..."
        />
        <button onClick={addTodo}>Add Todo</button>
      </div>

      <ul>
        {todos.map(todo => (
          <li key={todo.id}>
            <span 
              style={{ 
                textDecoration: todo.completed ? 'line-through' : 'none',
                cursor: 'pointer'
              }}
              onClick={() => todo.id && toggleTodo(todo.id)}
            >
              {todo.title}
            </span>
            <button onClick={() => todo.id && deleteTodo(todo.id)}>
              Delete
            </button>
          </li>
        ))}
      </ul>
    </div>
  );
};

export default TodoApp;
```

## Key Concepts Recap

### 1. **Schema Function**
- Defines your database structure
- Runs during database creation/upgrade
- Creates object stores and indexes

### 2. **Async/Await Pattern**
- All operations return Promises
- Use `await` for cleaner code
- Handle errors with try/catch

### 3. **Object Stores**
- Similar to tables in SQL databases
- Store your application data
- Access via `dbAPI.query(storeName)`

### 4. **Transactions**
- Operations are wrapped in transactions
- Default is 'readwrite'
- Specify 'readonly' for read operations

## Next Steps

Now that you've got the basics down, explore these topics:

- **[Database Operations](Database-Operations)** - Learn more about database management
- **[CRUD Operations](CRUD-Operations)** - Master data manipulation
- **[Querying Data](Querying-Data)** - Advanced querying techniques
- **[Complete Examples](Complete-Examples)** - More real-world examples

## Common Patterns

### Loading State Management

```typescript
const [isLoading, setIsLoading] = useState(true);
const [error, setError] = useState<string | null>(null);

useEffect(() => {
  const initDB = async () => {
    try {
      setIsLoading(true);
      const db = new IndexedDBAsyncAPI('app-db', schema, 1);
      await db.open();
      setDbAPI(db);
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Database initialization failed');
    } finally {
      setIsLoading(false);
    }
  };

  initDB();
}, []);
```

### Error Boundaries

```typescript
const performDatabaseOperation = async () => {
  try {
    const store = dbAPI.query('users');
    await store.add(userData);
  } catch (error) {
    console.error('Operation failed:', error);
    // Handle error appropriately
    throw new Error('Failed to save user data');
  }
};
```

Ready to dive deeper? Continue with [Basic Concepts](Basic-Concepts) to understand the underlying principles!
