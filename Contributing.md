# Contributing Guidelines

Thank you for your interest in contributing to React IndexedDB AsyncAPI! This document provides guidelines and information for contributors.

## Table of Contents
- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Setup](#development-setup)
- [Contributing Process](#contributing-process)
- [Coding Standards](#coding-standards)
- [Testing Guidelines](#testing-guidelines)
- [Documentation](#documentation)
- [Issue Guidelines](#issue-guidelines)
- [Pull Request Process](#pull-request-process)
- [Release Process](#release-process)

## Code of Conduct

### Our Pledge
We are committed to making participation in this project a harassment-free experience for everyone, regardless of age, body size, disability, ethnicity, gender identity and expression, level of experience, nationality, personal appearance, race, religion, or sexual identity and orientation.

### Our Standards
Examples of behavior that contributes to creating a positive environment include:
- Using welcoming and inclusive language
- Being respectful of differing viewpoints and experiences
- Gracefully accepting constructive criticism
- Focusing on what is best for the community
- Showing empathy towards other community members

### Enforcement
Instances of abusive, harassing, or otherwise unacceptable behavior may be reported by contacting the project team. All complaints will be reviewed and investigated promptly and fairly.

## Getting Started

### Prerequisites
- Node.js 14.x or higher
- npm or yarn package manager
- Git
- TypeScript knowledge
- Basic understanding of IndexedDB

### Fork and Clone
1. Fork the repository on GitHub
2. Clone your fork locally:
   ```bash
   git clone https://github.com/your-username/react-indexeddb-asyncapi.git
   cd react-indexeddb-asyncapi
   ```

3. Add the original repository as upstream:
   ```bash
   git remote add upstream https://github.com/original-owner/react-indexeddb-asyncapi.git
   ```

## Development Setup

### Install Dependencies
```bash
npm install
```

### Available Scripts
```bash
# Development build with watch mode
npm run dev

# Build for production
npm run build

# Run tests
npm test

# Run tests with coverage
npm run test:coverage

# Run linting
npm run lint

# Fix linting issues
npm run lint:fix

# Type checking
npm run type-check

# Generate documentation
npm run docs:build
```

### Project Structure
```
src/
├── index.ts              # Main export file
├── IndexedDBAsyncAPI.ts  # Core library implementation
├── types/               # TypeScript type definitions
│   ├── database.ts
│   ├── errors.ts
│   └── exports.ts
├── utils/               # Utility functions
│   ├── validation.ts
│   ├── cursor.ts
│   └── export.ts
└── __tests__/           # Test files
    ├── unit/
    ├── integration/
    └── fixtures/
```

## Contributing Process

### 1. Choose What to Work On
- Check the [issues](../../issues) for bugs, feature requests, or improvements
- Look for issues labeled `good first issue` if you're new to the project
- For new features, create an issue first to discuss the proposal

### 2. Create a Branch
```bash
git checkout -b feature/your-feature-name
# or
git checkout -b fix/issue-description
```

### 3. Make Your Changes
- Write clean, readable code
- Follow the coding standards below
- Add tests for new functionality
- Update documentation as needed

### 4. Test Your Changes
```bash
# Run all tests
npm test

# Run specific test file
npm test -- --testNamePattern="your-test"

# Run tests with coverage
npm run test:coverage
```

### 5. Commit Your Changes
Use conventional commit messages:
```bash
git commit -m "feat: add cursor pagination support"
git commit -m "fix: resolve transaction timeout issue"
git commit -m "docs: update API reference examples"
```

### Commit Message Format
```
type(scope): description

[optional body]

[optional footer]
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding or modifying tests
- `chore`: Maintenance tasks

## Coding Standards

### TypeScript Guidelines
- Use strict TypeScript configuration
- Provide comprehensive type definitions
- Avoid `any` types when possible
- Use interfaces for object shapes
- Use enums for constants

```typescript
// Good
interface DatabaseConfig {
  name: string;
  version: number;
  stores: StoreConfig[];
}

// Avoid
const config: any = {
  name: "db",
  version: 1
};
```

### Code Style
- Use 2 spaces for indentation
- Use semicolons
- Use single quotes for strings
- Use camelCase for variables and functions
- Use PascalCase for classes and interfaces
- Use UPPER_SNAKE_CASE for constants

```typescript
// Good
const DATABASE_VERSION = 1;
class IndexedDBAsyncAPI {
  private databaseName: string;
  
  async openDatabase(name: string): Promise<void> {
    // implementation
  }
}

// Avoid
const database_version = 1;
class indexeddb_async_api {
  private database_name: string;
}
```

### Error Handling
- Use custom error classes
- Provide meaningful error messages
- Include context in error objects

```typescript
class IndexedDBError extends Error {
  constructor(
    message: string,
    public code: string,
    public context?: Record<string, any>
  ) {
    super(message);
    this.name = 'IndexedDBError';
  }
}
```

### Async/Await Patterns
- Use async/await instead of Promises chains
- Handle errors properly with try/catch
- Use Promise.all for parallel operations

```typescript
// Good
async function getAllData(): Promise<MyData[]> {
  try {
    const [users, posts] = await Promise.all([
      this.getData('users'),
      this.getData('posts')
    ]);
    return [...users, ...posts];
  } catch (error) {
    throw new IndexedDBError('Failed to get all data', 'GET_ALL_ERROR');
  }
}
```

## Testing Guidelines

### Test Structure
- Use Jest for testing framework
- Follow AAA pattern (Arrange, Act, Assert)
- Use descriptive test names
- Group related tests with `describe` blocks

```typescript
describe('IndexedDBAsyncAPI', () => {
  describe('openDatabase', () => {
    it('should open database with correct name and version', async () => {
      // Arrange
      const api = new IndexedDBAsyncAPI();
      const dbName = 'test-db';
      const version = 1;

      // Act
      await api.openDatabase(dbName, version);

      // Assert
      expect(api.databaseName).toBe(dbName);
    });
  });
});
```

### Test Categories
1. **Unit Tests**: Test individual functions/methods
2. **Integration Tests**: Test component interactions
3. **End-to-End Tests**: Test complete workflows

### Mocking Guidelines
- Mock external dependencies
- Use Jest mocks for IndexedDB APIs
- Create test fixtures for complex data

```typescript
// Mock IndexedDB
const mockIndexedDB = {
  open: jest.fn(),
  deleteDatabase: jest.fn()
};

Object.defineProperty(window, 'indexedDB', {
  value: mockIndexedDB
});
```

### Coverage Requirements
- Minimum 80% code coverage
- 100% coverage for critical paths
- Test error scenarios and edge cases

## Documentation

### Code Documentation
- Use JSDoc comments for public APIs
- Document complex algorithms
- Provide usage examples

```typescript
/**
 * Opens a database connection with the specified schema.
 * 
 * @param name - The database name
 * @param version - The database version (optional, defaults to 1)
 * @param schema - The database schema definition
 * @returns Promise that resolves when database is opened
 * 
 * @example
 * ```typescript
 * const api = new IndexedDBAsyncAPI();
 * await api.openDatabase('myDB', 1, {
 *   stores: [{ name: 'users', keyPath: 'id' }]
 * });
 * ```
 */
async openDatabase(
  name: string, 
  version = 1, 
  schema: DatabaseSchema
): Promise<void> {
  // implementation
}
```

### Wiki Documentation
- Update relevant wiki pages for new features
- Include practical examples
- Keep documentation in sync with code changes
- Use clear, concise language

### README Updates
- Update feature list for new capabilities
- Add new examples if needed
- Update installation instructions if required

## Issue Guidelines

### Creating Issues
- Use issue templates when available
- Provide clear, descriptive titles
- Include reproduction steps for bugs
- Add relevant labels

### Bug Reports Should Include:
- Clear description of the problem
- Steps to reproduce
- Expected vs actual behavior
- Environment details (browser, Node.js version, etc.)
- Minimal code example
- Error messages and stack traces

### Feature Requests Should Include:
- Clear description of the proposed feature
- Use cases and benefits
- Proposed API design
- Implementation considerations

### Issue Labels
- `bug`: Something isn't working
- `enhancement`: New feature or request
- `documentation`: Documentation improvements
- `good first issue`: Good for newcomers
- `help wanted`: Extra attention is needed
- `priority: high/medium/low`: Issue priority

## Pull Request Process

### Before Submitting
- [ ] Tests pass locally
- [ ] Code follows style guidelines
- [ ] Documentation is updated
- [ ] Commit messages follow convention
- [ ] Branch is up to date with main

### PR Checklist
- [ ] Clear description of changes
- [ ] References relevant issues
- [ ] Includes tests for new functionality
- [ ] Updates documentation
- [ ] Follows coding standards
- [ ] No breaking changes (or documented)

### PR Template
```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] Manual testing performed

## Documentation
- [ ] Code comments updated
- [ ] Wiki documentation updated
- [ ] README updated (if needed)

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Tests pass
- [ ] No merge conflicts
```

### Review Process
1. Automated checks must pass
2. At least one maintainer review required
3. Address review feedback
4. Squash commits if requested
5. Merge when approved

## Release Process

### Versioning
We follow [Semantic Versioning](https://semver.org/):
- `MAJOR`: Breaking changes
- `MINOR`: New features (backward compatible)
- `PATCH`: Bug fixes (backward compatible)

### Release Steps
1. Update version in `package.json`
2. Update `CHANGELOG.md`
3. Create release PR
4. Tag release after merge
5. Publish to npm
6. Create GitHub release
7. Update documentation

### Changelog Format
```markdown
## [1.2.0] - 2025-07-06

### Added
- New cursor pagination feature
- Export/import validation

### Changed
- Improved error messages
- Updated TypeScript types

### Fixed
- Transaction timeout issue
- Memory leak in cursor operations

### Deprecated
- Old export format (will be removed in v2.0)
```

## Recognition

### Contributors
All contributors will be:
- Listed in the README
- Mentioned in release notes
- Added to the contributors list

### Maintainers
Maintainers are responsible for:
- Reviewing pull requests
- Managing releases
- Maintaining documentation
- Community support

## Getting Help

### Channels
- **GitHub Issues**: Bug reports and feature requests
- **GitHub Discussions**: General questions and community
- **Wiki**: Comprehensive documentation

### Support
For questions about contributing:
1. Check existing issues and documentation
2. Search GitHub discussions
3. Create a new discussion or issue
4. Be patient and respectful

---

Thank you for contributing to React IndexedDB AsyncAPI! Your contributions help make client-side data storage better for everyone.

*Last updated: July 6, 2025*
