# CLAUDE.md - WebGME Engine AI Assistant Guide

> **Version**: 2.30.0-beta
> **Last Updated**: 2025-11-18
> **Purpose**: Comprehensive guide for AI assistants working with the WebGME Engine codebase

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Architecture & Design](#architecture--design)
3. [Directory Structure](#directory-structure)
4. [Key Components](#key-components)
5. [Development Workflows](#development-workflows)
6. [Code Conventions](#code-conventions)
7. [Testing Guidelines](#testing-guidelines)
8. [Configuration System](#configuration-system)
9. [Common Tasks](#common-tasks)
10. [Important Patterns](#important-patterns)
11. [Troubleshooting](#troubleshooting)

---

## Project Overview

### What is WebGME Engine?

WebGME Engine is the core "engine" of the WebGME (Web-based Generic Modeling Environment) application. It provides:

- **Server-side infrastructure** for metamodeling and model management
- **Client API** for programmatic model access (browser and Node.js)
- **Storage abstraction** over MongoDB, Redis, and in-memory stores
- **Plugin system** for extensible model transformations
- **Add-on system** for background processing and monitoring
- **REST API** for external integrations
- **WebSocket support** for real-time collaboration

### Technology Stack

- **Runtime**: Node.js ≥14 (tested on 18.x and 20.x)
- **Database**: MongoDB ≥2.6
- **Cache/Scaling**: Redis (optional, for multi-node deployments)
- **Web Framework**: Express.js
- **Real-time**: Socket.io 2.5.0
- **Module System**: RequireJS (AMD) + CommonJS
- **Testing**: Mocha + Chai
- **Linting**: ESLint
- **Documentation**: JSDoc + RAML2HTML

### Dependencies of Note

- `q` - Promise library (pre-dates native Promises)
- `underscore` - Utility library
- `bcryptjs` - Password hashing
- `jsonwebtoken` - JWT authentication
- `@azure/msal-node` - Azure Active Directory integration
- `webgme-ot` - Operational transformation for collaborative editing
- `webgme-rust` - Rust-based performance optimizations

### Repository Links

- **Main Repo**: https://github.com/webgme/webgme-engine
- **Parent Project**: https://github.com/webgme/webgme (includes GUI)
- **Wiki**: https://github.com/webgme/webgme/wiki

---

## Architecture & Design

### Layered Architecture

WebGME Engine follows a strict **three-layer architecture**:

```
┌─────────────────────────────────────┐
│      Client Layer (Browser)         │  src/client/
│  - Client API                        │
│  - Plugin Manager                    │
│  - WebSocket client                  │
└─────────────────────────────────────┘
           ↕ (Socket.io/HTTP)
┌─────────────────────────────────────┐
│    Server Layer (Node.js only)      │  src/server/
│  - Express routes & middleware       │
│  - Storage implementations           │
│  - Worker management                 │
│  - Authentication & authorization    │
└─────────────────────────────────────┘
           ↕
┌─────────────────────────────────────┐
│  Common Layer (Isomorphic)          │  src/common/
│  - Core (metamodeling engine)       │
│  - Storage interface                 │
│  - Blob client                       │
│  - Executor client                   │
│  - Constants & utilities             │
└─────────────────────────────────────┘
```

### Core Architecture - Decorator Pattern

The **Core** is the heart of WebGME. It uses a **decorator/wrapper pattern** where each layer adds functionality:

```javascript
// Layered core structure
Base Storage (tree operations)
  → CoreTree (tree-specific operations)
    → CoreType (type system)
      → CoreRel (relations & containment)
        → CoreMeta (metamodeling)
          → CoreMixin (mixin support)
            → CoreConstraint (constraint checking)
              → Core (final public API)
                → CoreQ (promise-based wrapper)
```

**Key files** (in `src/common/core/`):
- `core.js` (218KB) - Main API with callbacks
- `coreQ.js` - Promise-based wrapper over `core.js`
- `coretree.js` - Tree data structure operations
- `coretypesetcore.js` - Type system
- `corerel.js` (60KB) - Relations, pointers, sets
- `metacore.js` - Metamodeling capabilities
- `constraintcore.js` - Constraint evaluation

### Storage Abstraction

```
Client Code
    ↓
Storage Interface (src/common/storage/project/interface.js)
    ↓
SafeStorage (validation wrapper)
    ↓
┌───────────┬──────────────┬─────────────┐
│   Mongo   │    Memory    │    Redis    │
│ (primary) │  (testing)   │  (scaling)  │
└───────────┴──────────────┴─────────────┘
```

**Storage implementations** (`src/server/storage/`):
- `mongo.js` - MongoDB adapter (production)
- `memory.js` - In-memory adapter (testing)
- `datastores/redisadapter.js` - Redis adapter (scaling)
- `safestorage.js` - Validation and safety wrapper
- `websocket.js` - WebSocket handler for real-time updates

### Plugin System

Plugins are the primary extension mechanism for WebGME:

```
PluginBase (src/plugin/PluginBase.js)
    ↓
Your Plugin (inherits)
    ↓
PluginManager (manages lifecycle)
    ├── NodeManager (server-side execution)
    ├── CLIManager (command-line execution)
    └── BrowserManager (client-side execution)
```

**Plugin execution flow**:
1. Plugin receives configuration and context (project, branch, activeNode)
2. Plugin's `main()` method is invoked
3. Plugin manipulates models via Core API
4. Plugin can commit changes, generate artifacts, send notifications
5. Plugin returns `PluginResult` with success/error status

### Add-on System

Add-ons run in the background and monitor changes:

```
AddOnBase (src/addon/AddOnBase.js)
    ↓
Your Add-on
    ↓
AddOnManager (lifecycle)
    ↓
BranchMonitor (watches for commits)
    ↓
update() called on each commit
```

**Core add-ons** (`src/addon/core/`):
- `ConstraintAddOn` - Validates constraints on commits
- `NotificationAddOn` - Sends notifications
- `TestAddOn` - Example/testing add-on

---

## Directory Structure

### Top-Level Layout

```
webgme-engine/
├── config/                 # Configuration system
│   ├── config.default.js   # Default configuration (370+ options)
│   ├── config.test.js      # Test environment config
│   ├── validator.js        # Config validation
│   └── index.js            # Config loader (respects NODE_ENV)
│
├── dist/                   # Build artifacts (generated)
│   └── webgme.classes.build.js  # Browserified bundle
│
├── docs/                   # Generated documentation
│   ├── REST/               # REST API docs (from RAML)
│   └── source/             # JSDoc documentation
│
├── seeds/                  # Project templates
│   ├── EmptyProject/       # Base seed
│   ├── SignalFlowSystem/   # Example seed
│   └── ActivePanels/       # Example seed
│
├── src/                    # Source code (see below)
│
├── test/                   # Mocha test suite
│   ├── _globals.js         # Test utilities and fixtures
│   ├── addon/              # Add-on tests
│   ├── bin/                # CLI tool tests
│   ├── client/             # Client API tests
│   ├── common/             # Common module tests
│   ├── config/             # Config tests
│   ├── issue/              # Issue regression tests
│   ├── plugin/             # Plugin tests
│   └── server/             # Server tests
│
├── test-karma/             # Browser tests (deprecated)
├── test-tmp/               # Temporary test files
├── utils/                  # Build and utility scripts
│   ├── prepublish.js       # Pre-publish tasks
│   ├── postinstall.js      # Post-install tasks
│   └── build/              # Build scripts
│
├── index.js                # Main entry point (exports public API)
├── package.json            # NPM package definition
├── .eslintrc.json          # ESLint configuration
└── jsdoc_conf.json         # JSDoc configuration
```

### Source Directory (`src/`)

```
src/
├── addon/                  # Add-on system
│   ├── AddOnBase.js        # Base class for add-ons
│   ├── addonmanager.js     # Add-on lifecycle manager
│   ├── branchmonitor.js    # Branch change monitor
│   └── core/               # Core add-ons
│
├── app/                    # Sample application pages
│   ├── index.html          # Main app page
│   └── login.html          # Login page
│
├── bin/                    # CLI executables (20 scripts)
│   ├── start_server.js     # Start WebGME server
│   ├── run_plugin.js       # Execute plugins
│   ├── usermanager.js      # User/org management
│   ├── import.js           # Import projects
│   ├── export.js           # Export projects
│   ├── merge.js            # Branch merging
│   ├── clean_up.js         # Database cleanup
│   ├── storage_stats.js    # Storage statistics
│   └── ...                 # More utilities
│
├── client/                 # Client API (browser/Node.js)
│   ├── client.js           # Main client (81KB)
│   ├── gmeNodeGetter.js    # Read operations
│   ├── gmeNodeSetter.js    # Write operations (113KB)
│   └── pluginmanager.js    # Client-side plugin execution
│
├── common/                 # Isomorphic code
│   ├── Constants.js        # Global constants
│   ├── EventDispatcher.js  # Event system
│   ├── regexp.js           # Validation patterns
│   │
│   ├── core/               # Core metamodeling engine (24 modules)
│   │   ├── core.js         # Main API (218KB, 6600+ lines)
│   │   ├── coreQ.js        # Promise-based wrapper
│   │   ├── coretree.js     # Tree operations
│   │   ├── corerel.js      # Relations (60KB)
│   │   ├── metacore.js     # Metamodeling
│   │   ├── corediff.js     # Diff/patch (128KB)
│   │   ├── librarycore.js  # Library management (53KB)
│   │   └── ...             # More core modules
│   │
│   ├── storage/            # Storage abstraction
│   │   ├── nodestorage.js  # Node.js API
│   │   ├── browserstorage.js  # Browser API
│   │   ├── project/        # Project abstraction
│   │   └── storageclasses/ # Editor storage, watchers
│   │
│   ├── blob/               # Blob (file) management
│   │   ├── BlobClient.js   # Client API
│   │   └── Artifact.js     # Artifact handling
│   │
│   └── executor/           # Job execution
│       ├── ExecutorClient.js
│       └── JobInfo.js
│
├── docs/                   # Source documentation
│
├── plugin/                 # Plugin system
│   ├── PluginBase.js       # Base class for plugins
│   ├── managerbase.js      # Manager base class
│   ├── climanager.js       # CLI execution
│   ├── nodemanager.js      # Server execution
│   │
│   └── coreplugins/        # Core plugins (20 plugins)
│       ├── PluginGenerator/
│       ├── AddOnGenerator/
│       ├── ConstraintEvaluator/
│       ├── ExecutorPlugin/
│       └── ...
│
└── server/                 # Server-only code
    ├── standalone.js       # Standalone server (47KB)
    ├── logger.js           # Logging system
    │
    ├── api/                # REST API
    │   ├── index.js        # API routes (95KB)
    │   └── webgme-api-v1.raml  # API specification (33KB)
    │
    ├── middleware/         # Express middleware
    │   ├── auth/           # Authentication
    │   │   ├── gmeauth.js  # Main auth (54KB)
    │   │   ├── defaultauthorizer.js
    │   │   ├── authorizerbase.js
    │   │   ├── WebgmeAADClient.js  # Azure AD
    │   │   └── localtokengenerator.js  # JWT
    │   │
    │   ├── blob/           # Blob server
    │   └── executor/       # Executor server
    │
    ├── storage/            # Storage implementations
    │   ├── mongo.js        # MongoDB (20KB)
    │   ├── memory.js       # In-memory (17KB)
    │   ├── safestorage.js  # Validation wrapper (63KB)
    │   ├── websocket.js    # WebSocket handler (55KB)
    │   └── datastores/     # Redis adapter
    │
    ├── worker/             # Worker management
    │   ├── workerrequests.js  # Request handling (73KB)
    │   ├── serverworkermanager.js
    │   └── simpleworker.js
    │
    └── webhooks/           # Webhook system
        ├── WebhookManager.js
        └── hookMessenger.js
```

---

## Key Components

### 1. Core (`src/common/core/`)

The **Core** is the metamodeling engine. It provides operations for:

- **Loading/Saving**: `loadRoot()`, `persist()`, `loadByPath()`
- **Node Operations**: `createNode()`, `deleteNode()`, `copyNode()`, `moveNode()`
- **Attributes**: `getAttribute()`, `setAttribute()`, `getAttributeNames()`
- **Pointers**: `getPointerPath()`, `setPointer()`, `getCollectionNames()`
- **Sets**: `getMemberPaths()`, `addMember()`, `delMember()`
- **Meta**: `getMetaType()`, `isValidChildOf()`, `getValidAttributeNames()`
- **Constraints**: `getConstraint()`, `validateNode()`
- **Mixins**: `getMixinNodes()`, `canSetAsMixin()`
- **Libraries**: `getLibraryNames()`, `updateLibrary()`

**Important**: Core has two versions:
- `src/common/core/core.js` - Callback-based API
- `src/common/core/coreQ.js` - Promise-based API (recommended)

**Usage pattern**:
```javascript
const Core = require('webgme-engine').Core;
const core = new Core(project, options);

// Load root
const rootNode = await core.loadRoot(commitHash);

// Navigate model
const children = await core.loadChildren(rootNode);
const name = core.getAttribute(children[0], 'name');

// Modify model
const newNode = core.createNode({parent: rootNode, base: metaNode});
core.setAttribute(newNode, 'name', 'MyNode');

// Persist changes
const newHash = await core.persist(rootNode);
```

### 2. Storage (`src/common/storage/` & `src/server/storage/`)

Storage provides project-level operations:

**Key methods**:
- `createProject()`, `deleteProject()`, `getProjects()`
- `getBranches()`, `getCommits()`, `makeCommit()`
- `setBranchHash()`, `getBranchHash()`
- `getTags()`, `createTag()`, `deleteTag()`
- `getCommonAncestorCommit()`, `getHistory()`

**Getting storage instance**:
```javascript
const webgme = require('webgme-engine');
const gmeConfig = webgme.getGmeConfig();
const logger = webgme.Logger.create('gme');
const gmeAuth = await webgme.getGmeAuth(gmeConfig);
const storage = webgme.getStorage(logger, gmeConfig, gmeAuth);

await storage.openDatabase();
const project = await storage.openProject('guest+MyProject');
const branches = await project.getBranches();
```

### 3. Client API (`src/client/client.js`)

The Client provides high-level model access from browser or Node.js:

**Key features**:
- Territory-based model subscription (automatic updates)
- Transaction support (batch operations)
- Plugin execution
- Undo/redo
- Change notifications

**Usage**:
```javascript
const Client = require('webgme-engine/src/client/client');
const client = new Client(gmeConfig);

await client.connectToDatabase();
const projectId = 'guest+MyProject';
await client.selectProject(projectId);
await client.selectBranch('master');

// Subscribe to changes
const territoryId = client.addUI({}, (events) => {
    events.forEach(event => {
        console.log('Node changed:', event.eid);
    });
});

// Get node
const rootHash = client.getActiveRootHash();
client.getNode(rootHash); // Returns node object
```

### 4. Plugin System (`src/plugin/`)

**Creating a plugin**:

1. Inherit from `PluginBase`
2. Implement `main(callback)` method
3. Use `this.core`, `this.rootNode`, `this.activeNode`
4. Return result via `callback(null, this.result)`

**Example**:
```javascript
const PluginBase = require('plugin/PluginBase');

class MyPlugin extends PluginBase {
    async main(callback) {
        const activeNode = this.activeNode;
        const core = this.core;

        // Read model
        const name = core.getAttribute(activeNode, 'name');
        this.logger.info(`Processing: ${name}`);

        // Modify model
        core.setAttribute(activeNode, 'processed', true);

        // Commit changes
        const commitHash = await this.project.makeCommit(
            this.branchName,
            [this.currentHash],
            this.rootHash,
            this.rootNode,
            `Plugin ${this.getName()} processed ${name}`
        );

        this.result.setSuccess(true);
        callback(null, this.result);
    }
}

module.exports = MyPlugin;
```

**Running plugins**:
```bash
# CLI
node src/bin/run_plugin.js MyPlugin -p guest+MyProject -b master

# Programmatically
const PluginCliManager = require('webgme-engine').PluginCliManager;
const manager = new PluginCliManager(null, logger, gmeConfig);
const context = {
    project: project,
    branchName: 'master',
    activeNode: '/path/to/node'
};
const result = await manager.executePlugin('MyPlugin', config, context);
```

### 5. Add-on System (`src/addon/`)

**Creating an add-on**:

```javascript
const AddOnBase = require('addon/AddOnBase');

class MyAddOn extends AddOnBase {
    async update(rootNode, commitObject, callback) {
        const core = this.core;

        // Process the new commit
        this.logger.info('Commit:', commitObject.message);

        // Can read model, send notifications, etc.
        // Cannot modify the model directly

        callback(null, this.updateResult);
    }
}

module.exports = MyAddOn;
```

**Key differences from plugins**:
- Add-ons monitor branches, plugins are one-shot executions
- Add-ons are read-only, plugins can modify models
- Add-ons run automatically, plugins are manually invoked

### 6. Authentication (`src/server/middleware/auth/`)

WebGME supports multiple auth strategies:

**Built-in authentication**:
- Guest access (default)
- User registration
- Password-based login
- JWT tokens
- Password reset

**Azure Active Directory**:
- OAuth2 integration via `@azure/msal-node`
- Configured in `gmeConfig.authentication.azureActiveDirectory`

**Custom authorization**:
- Extend `AuthorizerBase`
- Implement `getAccessRights(userId, entityId, entityType)`

**Authorization levels**:
- `read` - Can view project
- `write` - Can commit changes
- `delete` - Can delete project

### 7. Webhooks (`src/server/webhooks/`)

Webhooks trigger HTTP callbacks on events:

**Managing webhooks**:
```bash
node src/bin/manage_webhooks.js add -p MyProject -u http://example.com/hook -e COMMIT
```

**Event types**:
- `COMMIT` - New commits
- `UPDATE` - Branch updates
- `TAG_CREATED`, `TAG_DELETED`
- `PROJECT_CREATED`, `PROJECT_DELETED`

### 8. Executor (`src/common/executor/`)

The Executor runs background jobs (typically on external workers):

**Client usage**:
```javascript
const ExecutorClient = require('common/executor/ExecutorClient');
const executor = new ExecutorClient({serverUrl: '...'});

const jobInfo = {
    name: 'MyJob',
    hash: artifactHash, // Input artifact
    args: ['--flag', 'value']
};

const jobId = await executor.createJob(jobInfo);
const status = await executor.getInfo(jobId);
// status.status: 'CREATED', 'RUNNING', 'SUCCESS', 'FAILED'

const resultHash = status.resultHash; // Output artifact
```

---

## Development Workflows

### Setup

```bash
# Clone repository
git clone https://github.com/webgme/webgme-engine.git
cd webgme-engine

# Install dependencies
npm install

# Start MongoDB (in separate terminal)
mongod --dbpath /path/to/data

# Start server
npm start
# or
node src/bin/start_server.js
```

### Running Tests

```bash
# All tests
npm test

# With coverage
npm run test_cover

# Specific test file
node node_modules/mocha/bin/mocha test/server/storage/mongo.spec.js

# CI mode
npm run test_ci
```

**Test requirements**:
- MongoDB must be running
- Redis must be running (for Redis-specific tests)
- Tests use `test-tmp/` for temporary files

### Linting

```bash
# Lint all files
npm run lint

# Auto-fix issues
npx eslint . --fix
```

### Building Documentation

```bash
# Generate JSDoc
npm run docs

# View docs
open docs/source/index.html

# REST API docs are generated on prepublish/postinstall
open docs/REST/index.html
```

### Creating a Plugin

```bash
# Use PluginGenerator to scaffold
node src/bin/run_plugin.js PluginGenerator -p MyProject -a /path/to/output

# Or manually:
# 1. Create plugin directory: src/plugin/MyPlugin/
# 2. Create MyPlugin/MyPlugin.js (inherit from PluginBase)
# 3. Create MyPlugin/metadata.json
# 4. Add to gmeConfig.plugin.basePaths if external
```

### Creating an Add-on

```bash
# Use AddOnGenerator
node src/bin/run_plugin.js AddOnGenerator -p MyProject -a /path/to/output

# Enable in config
# gmeConfig.addOn.enable = true
# gmeConfig.addOn.basePaths.push('/path/to/addon')
```

### Importing/Exporting Projects

```bash
# Export
node src/bin/export.js -p guest+MyProject -o myproject.webgmex

# Import
node src/bin/import.js -f myproject.webgmex -p guest+ImportedProject
```

### User Management

```bash
# Create user
node src/bin/usermanager.js add -u username -e user@example.com -p password

# Grant project access
node src/bin/usermanager.js authorize -u username -p MyProject -r write

# Create organization
node src/bin/usermanager.js addorg -o myorg -u admin_user
```

### Database Cleanup

```bash
# List old projects
node src/bin/clean_up.js --list --older-than 30

# Delete projects without commits in 30 days
node src/bin/clean_up.js --delete --older-than 30

# Get storage statistics
node src/bin/storage_stats.js
```

---

## Code Conventions

### ESLint Rules

WebGME Engine enforces strict ESLint rules:

**Indentation**: 4 spaces
```javascript
function example() {
    if (condition) {
        doSomething();
    }
}
```

**Quotes**: Single quotes
```javascript
const str = 'hello';  // ✓
const str = "hello";  // ✗
```

**Semicolons**: Required
```javascript
const x = 5;  // ✓
const x = 5   // ✗
```

**Braces**: Required for all blocks
```javascript
if (condition) {
    return true;  // ✓
}

if (condition) return true;  // ✗
```

**Equality**: Use `===` and `!==`
```javascript
if (x === 5) { }  // ✓
if (x == 5) { }   // ✗
```

**Function spacing**:
```javascript
function named() { }       // No space before parens
const anon = function () { };  // Space before parens
const arrow = async () => { }; // Space before parens
```

**Max line length**: 120 characters

**Camel case**: Enforced
```javascript
const myVariable = 5;     // ✓
const my_variable = 5;    // ✗
```

### Naming Conventions

**Classes**: PascalCase
```javascript
class PluginBase { }
class CoreAssert { }
class SafeStorage { }
```

**Functions/Methods**: camelCase
```javascript
function loadRoot() { }
getAttributeNames() { }
```

**Constants**: UPPER_SNAKE_CASE
```javascript
const STORAGE_CONSTANTS = { };
const REGEXP = { };
```

**Private members**: Prefix with `_`
```javascript
this._core = core;
this._logger = logger;
```

### File Organization

**UMD Pattern** (for isomorphic modules):
```javascript
(function (factory) {
    if (typeof define === 'function' && define.amd) {
        // AMD (RequireJS)
        define(['dependency'], factory);
    } else if (typeof module === 'object' && module.exports) {
        // CommonJS (Node.js)
        module.exports = factory(require('dependency'));
    }
}(function (dependency) {
    'use strict';

    // Module code

    return exports;
}));
```

**Server modules** (CommonJS):
```javascript
'use strict';

const dependency = require('./dependency');

function MyModule() {
    // ...
}

module.exports = MyModule;
```

**Client modules** (AMD):
```javascript
define(['dependency'], function (dependency) {
    'use strict';

    function MyModule() {
        // ...
    }

    return MyModule;
});
```

### JSDoc Comments

Always document public APIs:

```javascript
/**
 * Loads the root node of the project.
 * @param {string} commitHash - The commit hash to load from.
 * @returns {Promise<module:Core~Node>} The root node.
 */
async loadRoot(commitHash) {
    // ...
}
```

**Common JSDoc tags**:
- `@param {type} name - description`
- `@returns {type} description`
- `@throws {ErrorType} description`
- `@example`
- `@deprecated`
- `@see`

---

## Testing Guidelines

### Test Structure

All tests are in the `test/` directory and use **Mocha + Chai**.

**Basic test structure**:
```javascript
const testFixture = require('../_globals');

describe('MyModule', function () {
    const expect = testFixture.expect;
    const logger = testFixture.logger.fork('test');
    const gmeConfig = testFixture.getGmeConfig();

    let storage;

    before(async function () {
        storage = await testFixture.getMongoStorage(logger, gmeConfig);
    });

    after(async function () {
        await storage.closeDatabase();
    });

    it('should do something', async function () {
        const result = await doSomething();
        expect(result).to.equal(expected);
    });
});
```

### Test Utilities (`test/_globals.js`)

**Key helpers**:

```javascript
const testFixture = require('./_globals');

// Get unique config per test
const gmeConfig = testFixture.getGmeConfig();

// Get storage instances
const mongoStorage = await testFixture.getMongoStorage(logger, gmeConfig);
const memoryStorage = testFixture.getMemoryStorage(logger, gmeConfig);
const redisStorage = testFixture.getRedisStorage(logger, gmeConfig);

// Clear DB and get auth
const {gmeAuth, safeStorage, project} = await testFixture.clearDBAndGetGMEAuth(
    gmeConfig,
    projectName
);

// Import project from .webgmex
await testFixture.importProject(storage, {
    projectName: 'testProject',
    logger: logger,
    gmeConfig: gmeConfig,
    branchName: 'master',
    userName: 'guest',
    projectSeed: 'test/seeds/EmptyProject.webgmex'
});

// Core assertions
const core = new testFixture.Core(project, options);
```

### Running Specific Tests

```bash
# Single test file
mocha test/common/core/core.spec.js

# Test pattern
mocha test/common/**/*.spec.js

# With grep
mocha --grep "loadRoot" test/

# With timeout
mocha --timeout 5000 test/
```

### Test Best Practices

1. **Use async/await**: Prefer async/await over callbacks or promises
2. **Clean up resources**: Always close storage, auth in `after()` hooks
3. **Unique configs**: Use `testFixture.getGmeConfig()` for isolation
4. **Descriptive names**: Test names should clearly state what's being tested
5. **One assertion per test**: Keep tests focused
6. **Avoid test dependencies**: Tests should be runnable in any order

### Coverage

```bash
npm run test_cover
open coverage/index.html
```

Target coverage: >80% for core modules

---

## Configuration System

### Loading Configuration

Configuration is loaded from `config/index.js`:

```javascript
const webgme = require('webgme-engine');
const gmeConfig = webgme.getGmeConfig();
// Loads config/config.<NODE_ENV>.js or config/config.default.js
```

**Environment-based loading**:
```bash
NODE_ENV=production node src/bin/start_server.js
# Loads config/config.production.js
```

### Configuration Files

**Available configs**:
- `config/config.default.js` - Default configuration (370+ options)
- `config/config.test.js` - Test environment
- `config/config.redis.js` - Redis configuration
- Custom: `config/config.<name>.js`

**Validation**: All configs are validated by `config/validator.js`

### Environment Variable Overrides

Override any config via environment variables:

```bash
# Pattern: WEBGME_<section>_<subsection>_<key>=<value>

WEBGME_server_port=9999 node src/bin/start_server.js
WEBGME_mongo_uri=mongodb://localhost:27018/webgme npm start
WEBGME_authentication_enable=true npm start
```

**Nested values**:
```bash
WEBGME_authentication_jwt_expiresIn=86400
WEBGME_plugin_allowServerExecution=false
```

### Key Configuration Sections

#### Server Configuration
```javascript
gmeConfig.server = {
    port: 8888,
    host: '0.0.0.0',
    timeout: 60000,
    maxWorkers: 10,
    https: {
        enable: false,
        certFile: 'server.crt',
        keyFile: 'server.key'
    }
};
```

#### MongoDB Configuration
```javascript
gmeConfig.mongo = {
    uri: 'mongodb://127.0.0.1:27017/webgme',
    options: {
        useNewUrlParser: true,
        useUnifiedTopology: true
    }
};
```

#### Authentication Configuration
```javascript
gmeConfig.authentication = {
    enable: false,
    allowGuests: true,
    allowUserRegistration: true,
    guestAccount: 'guest',
    jwt: {
        expiresIn: 3600 * 24 * 7,
        cookieId: 'access_token'
    }
};
```

#### Plugin Configuration
```javascript
gmeConfig.plugin = {
    allowServerExecution: true,
    basePaths: ['src/plugin/coreplugins'],
    // Add custom plugin paths:
    // basePaths: ['src/plugin/coreplugins', '/custom/plugins']
};
```

#### Storage Configuration
```javascript
gmeConfig.storage = {
    cache: 2000,
    loadBucketSize: 100,
    loadBucketTimer: 10,
    clientCacheSize: 2000000,
    broadcastProjectEvents: false,
    maxEmittedCommits: 100
};
```

### Client-Safe Configuration

Not all config is safe to send to browser. Use:

```javascript
const getClientConfig = require('config/getclientconfig');
const clientConfig = getClientConfig(gmeConfig);
// Only includes client-safe settings
```

---

## Common Tasks

### Task: Start Server Programmatically

```javascript
const webgme = require('webgme-engine');
const gmeConfig = webgme.getGmeConfig();

const server = webgme.standaloneServer(gmeConfig);
server.start((err) => {
    if (err) {
        console.error('Failed to start:', err);
        process.exit(1);
    }
    console.log('Server running on port', gmeConfig.server.port);
});
```

### Task: Create and Modify a Project

```javascript
const webgme = require('webgme-engine');

async function example() {
    const gmeConfig = webgme.getGmeConfig();
    const logger = webgme.Logger.create('example');

    // Get storage
    const gmeAuth = await webgme.getGmeAuth(gmeConfig);
    const storage = webgme.getStorage(logger, gmeConfig, gmeAuth);
    await storage.openDatabase();

    // Create project
    const project = await storage.createProject('guest', 'MyProject');
    const Core = webgme.Core;
    const core = new Core(project, {
        globConf: gmeConfig,
        logger: logger.fork('core')
    });

    // Create initial model
    const rootNode = core.createNode({parent: null});
    const hash = await core.persist(rootNode);

    // Make initial commit
    await project.makeCommit(
        'master',
        [],
        hash,
        rootNode,
        'Initial commit'
    );

    await storage.closeDatabase();
}
```

### Task: Read a Model

```javascript
async function readModel(projectName, branchName) {
    const storage = /* get storage */;
    const project = await storage.openProject(projectName);
    const Core = webgme.Core;
    const core = new Core(project, {/*...*/});

    // Get branch hash
    const branches = await project.getBranches();
    const commitHash = branches[branchName];

    // Load model
    const commit = await project.loadObject(commitHash);
    const rootNode = await core.loadRoot(commit.root);

    // Traverse model
    const children = await core.loadChildren(rootNode);
    for (const child of children) {
        const name = core.getAttribute(child, 'name');
        const path = core.getPath(child);
        console.log(path, name);
    }
}
```

### Task: Merge Branches

```bash
# CLI
node src/bin/merge.js -p guest+MyProject -s feature-branch -d master

# Programmatically
const core = /* get core */;
const project = /* get project */;

const result = await core.tryToConcatChanges({
    projectId: project.projectId,
    branchOrCommitA: 'master',
    branchOrCommitB: 'feature',
    project: project
});

if (result.conflict) {
    console.error('Merge conflict!', result.conflict);
} else {
    await project.setBranchHash('master', result.finalCommitHash, result.baseCommitHash);
}
```

### Task: Working with Artifacts (Blobs)

```javascript
const BlobClient = require('common/blob/BlobClient');
const Artifact = require('common/blob/Artifact');

const blobClient = new BlobClient({
    serverUrl: gmeConfig.blob.url,
    logger: logger
});

// Create artifact
const artifact = blobClient.createArtifact('MyArtifact');
await artifact.addFile('file.txt', 'Hello World!');
const hash = await artifact.save();

// Retrieve artifact
const retrieved = await blobClient.getArtifact(hash);
const content = await retrieved.getFileContent('file.txt');
console.log(content.toString()); // 'Hello World!'
```

### Task: Execute Plugin Programmatically

```javascript
const PluginCliManager = webgme.PluginCliManager;

async function runPlugin(pluginName, projectName, branchName) {
    const manager = new PluginCliManager(null, logger, gmeConfig);

    // Load project
    await manager.initializeDatabase();
    const project = await manager.getProject(projectName);

    // Setup context
    const context = {
        project: project,
        branchName: branchName,
        activeNode: '' // Root node
    };

    // Execute
    const result = await manager.executePlugin(pluginName, {}, context);

    if (result.success) {
        console.log('Plugin succeeded:', result.messages);
    } else {
        console.error('Plugin failed:', result.error);
    }

    await manager.cleanUp();
}
```

### Task: Subscribe to Changes (Client)

```javascript
const Client = require('webgme-engine/src/client/client');

const client = new Client(gmeConfig);
await client.connectToDatabase();
await client.selectProject('guest+MyProject');
await client.selectBranch('master');

// Define territory (nodes to watch)
const territory = {
    '': {children: 1}  // Root + immediate children
};

// Add UI (subscriber)
const territoryId = client.addUI(null, (events) => {
    events.forEach(event => {
        if (event.etype === 'load') {
            console.log('Node loaded:', event.eid);
        } else if (event.etype === 'update') {
            console.log('Node updated:', event.eid);
        } else if (event.etype === 'unload') {
            console.log('Node unloaded:', event.eid);
        }
    });
});

// Update territory
client.updateTerritory(territoryId, territory);

// Later: remove subscription
client.removeUI(territoryId);
```

---

## Important Patterns

### Pattern: UMD (Universal Module Definition)

Many modules use UMD to work in both Node.js and browser:

```javascript
(function (factory) {
    if (typeof define === 'function' && define.amd) {
        // AMD
        define(['dep1', 'dep2'], factory);
    } else if (typeof module === 'object' && module.exports) {
        // CommonJS
        module.exports = factory(require('dep1'), require('dep2'));
    }
}(function (dep1, dep2) {
    'use strict';

    // Module code

    return MyModule;
}));
```

### Pattern: Q Promises

WebGME uses the `q` library (pre-dates native Promises):

```javascript
const Q = require('q');

function asyncOperation() {
    const deferred = Q.defer();

    doAsync((err, result) => {
        if (err) {
            deferred.reject(err);
        } else {
            deferred.resolve(result);
        }
    });

    return deferred.promise;
}

// Can convert to callback
asyncOperation().nodeify(callback);
```

**Converting to async/await**:
```javascript
const result = await asyncOperation();
```

### Pattern: Core Node Manipulation

```javascript
// Always load before accessing
const node = await core.loadByPath(rootNode, '/path/to/node');

// Attributes
const attr = core.getAttribute(node, 'name');
core.setAttribute(node, 'name', 'NewName');

// Pointers
const targetPath = core.getPointerPath(node, 'base');
const target = await core.loadPointer(node, 'base');
core.setPointer(node, 'dst', targetNode);

// Sets
const members = await core.loadMembers(node, 'children');
core.addMember(node, 'children', childNode);
core.delMember(node, 'children', childPath);

// Always persist after changes
const newHash = await core.persist(rootNode);
```

### Pattern: Safe Storage Access

Always wrap storage access with try/catch:

```javascript
async function safeOperation() {
    let storage;
    try {
        storage = webgme.getStorage(logger, gmeConfig, gmeAuth);
        await storage.openDatabase();

        // Perform operations
        const projects = await storage.getProjects({});

        return projects;
    } catch (err) {
        logger.error('Storage operation failed:', err);
        throw err;
    } finally {
        if (storage) {
            await storage.closeDatabase();
        }
    }
}
```

### Pattern: Plugin Result Handling

```javascript
class MyPlugin extends PluginBase {
    async main(callback) {
        try {
            // Plugin logic
            const success = await doWork();

            if (success) {
                this.result.setSuccess(true);
                this.result.addMessage('Work completed successfully');
            } else {
                this.result.setSuccess(false);
                this.result.addMessage('Work failed');
            }

            callback(null, this.result);
        } catch (err) {
            this.logger.error('Plugin error:', err);
            this.result.setSuccess(false);
            this.result.addMessage(err.message);
            callback(err, this.result);
        }
    }
}
```

### Pattern: Territory Management (Client)

```javascript
// Define what to load
const territory = {
    '': {children: 1},           // Root + children
    '/a/b/c': {children: 0},     // Specific node
    '/x': {children: 2}          // Node + grandchildren
};

// Update triggers event callback with changes
client.updateTerritory(territoryId, territory);

// Event types:
// - 'load': Node newly loaded
// - 'update': Node changed
// - 'unload': Node removed from territory
```

### Pattern: Commit with Core

```javascript
// Make changes
core.setAttribute(node, 'modified', true);
const newNode = core.createNode({parent: rootNode});

// Persist to get new root hash
const rootHash = await core.persist(rootNode);

// Create commit
const commitHash = await project.makeCommit(
    'master',                    // branch
    [currentCommitHash],         // parents
    rootHash,                    // root hash
    rootNode,                    // root object
    'Commit message'            // message
);

// Update branch pointer
await project.setBranchHash('master', commitHash, currentCommitHash);
```

---

## Troubleshooting

### Issue: "Cannot find module"

**Cause**: RequireJS paths not configured
**Solution**: Ensure `webgme.addToRequireJsPaths(gmeConfig)` is called

```javascript
const webgme = require('webgme-engine');
const gmeConfig = webgme.getGmeConfig();
webgme.addToRequireJsPaths(gmeConfig); // Important!
```

### Issue: "Database connection failed"

**Cause**: MongoDB not running or wrong URI
**Solution**:
```bash
# Check MongoDB is running
ps aux | grep mongod

# Test connection
mongo --eval "db.stats()"

# Check config
echo $WEBGME_mongo_uri
# or in config file:
gmeConfig.mongo.uri = 'mongodb://127.0.0.1:27017/webgme';
```

### Issue: "Authentication required"

**Cause**: Auth enabled but no valid credentials
**Solution**:
```bash
# Disable auth for testing
WEBGME_authentication_enable=false npm start

# Or create user
node src/bin/usermanager.js add -u testuser -p password
```

### Issue: "Plugin not found"

**Cause**: Plugin path not in `gmeConfig.plugin.basePaths`
**Solution**:
```javascript
gmeConfig.plugin.basePaths.push('/path/to/custom/plugins');
webgme.addToRequireJsPaths(gmeConfig);
```

### Issue: "Core assertion error"

**Cause**: Invalid operation on core node
**Common causes**:
1. Node not loaded: Use `await core.loadByPath()` or `await core.loadPointer()`
2. Invalid parent: Check node relationships
3. Meta violation: Check `core.isValidChildOf(parent, base)`

**Debug**:
```javascript
// Check node is loaded
if (!core.isValidNode(node)) {
    throw new Error('Invalid node');
}

// Check meta constraints
const validChildren = core.getValidChildrenPaths(parent);
console.log('Valid children:', validChildren);
```

### Issue: "Out of memory" (large models)

**Cause**: Loading entire model into memory
**Solution**: Use lazy loading and streaming

```javascript
// Bad: Load all children
const children = await core.loadChildren(rootNode);

// Good: Load on demand
const childPaths = core.getChildrenPaths(rootNode);
for (const path of childPaths) {
    const child = await core.loadByPath(rootNode, path);
    // Process child
    core.unloadLibrary(path); // Free memory if possible
}
```

### Issue: Tests failing with "ECONNREFUSED"

**Cause**: MongoDB or Redis not running
**Solution**:
```bash
# Start MongoDB (separate terminal)
mongod --dbpath /path/to/data

# Start Redis (if needed)
redis-server

# Or skip Redis tests
mocha test/ --grep -v "Redis"
```

### Issue: "Branch hash mismatch"

**Cause**: Concurrent modification or stale hash
**Solution**: Fetch latest hash before committing

```javascript
const branches = await project.getBranches();
const currentHash = branches[branchName];

// Use currentHash as base
await project.setBranchHash(branchName, newHash, currentHash);
```

### Issue: Plugin execution timeout

**Cause**: Plugin running too long
**Solution**: Increase timeout or optimize plugin

```javascript
// In plugin metadata.json
{
    "configStructure": [
        {
            "name": "timeout",
            "value": 600000,
            "valueType": "number"
        }
    ]
}

// Or in CLI
node src/bin/run_plugin.js MyPlugin -p Project --timeout 600000
```

### Debug Logging

Enable debug output:

```bash
# All debug logs
DEBUG=gme:* npm start

# Specific module
DEBUG=gme:server:standalone npm start

# Multiple patterns
DEBUG=gme:core:*,gme:storage:* npm start

# Exclude patterns
DEBUG=gme:*,-gme:server:worker:* npm start
```

**In code**:
```javascript
const debug = require('debug')('myapp:module');
debug('Something happened: %s', value);
```

---

## Additional Resources

### Documentation

- **JSDoc**: `npm run docs` → `docs/source/index.html`
- **REST API**: `docs/REST/index.html` (generated from RAML)
- **Wiki**: https://github.com/webgme/webgme/wiki
- **API Reference**: Available in JSDoc

### Example Projects

- **Seeds**: `seeds/` directory contains example projects
- **Core Plugins**: `src/plugin/coreplugins/` for plugin examples
- **Tests**: `test/` directory shows usage patterns

### Related Repositories

- **webgme/webgme** - Full WebGME with GUI
- **webgme/webgme-cli** - CLI tools for WebGME projects
- **webgme/bindings** - Language bindings (Python, etc.)

### Community

- **Issues**: https://github.com/webgme/webgme-engine/issues
- **Discussions**: https://github.com/webgme/webgme/discussions

---

## Quick Reference

### CLI Commands

```bash
# Server
node src/bin/start_server.js [--port 8888]

# Plugins
node src/bin/run_plugin.js <PluginName> -p <project> [-b <branch>]

# Import/Export
node src/bin/export.js -p <project> -o <file.webgmex>
node src/bin/import.js -f <file.webgmex> -p <project>

# Users
node src/bin/usermanager.js add -u <user> -p <password>
node src/bin/usermanager.js authorize -u <user> -p <project> -r <read|write|delete>

# Merge
node src/bin/merge.js -p <project> -s <source> -d <dest>

# Cleanup
node src/bin/clean_up.js --list [--older-than <days>]
node src/bin/storage_stats.js
```

### Environment Variables

```bash
NODE_ENV=production              # Load config.production.js
WEBGME_server_port=9999          # Override server port
WEBGME_mongo_uri=<uri>           # MongoDB connection
WEBGME_authentication_enable=true # Enable auth
DEBUG=gme:*                       # Enable debug logging
```

### Common Imports

```javascript
// Public API
const webgme = require('webgme-engine');
const Core = webgme.Core;
const Logger = webgme.Logger;
const PluginCliManager = webgme.PluginCliManager;

// Get instances
const gmeConfig = webgme.getGmeConfig();
const server = webgme.standaloneServer(gmeConfig);
const gmeAuth = await webgme.getGmeAuth(gmeConfig);
const storage = webgme.getStorage(logger, gmeConfig, gmeAuth);

// Base classes
const PluginBase = require('plugin/PluginBase');
const AddOnBase = require('addon/AddOnBase');
const AuthorizerBase = webgme.AuthorizerBase;
```

---

## Version History

- **2.30.0-beta**: Current version
- **2.29.0**: Latest stable release
- **2.28.0**: Extended getProjects API, Node 18/20 support
- **2.27.0**: Azure AD authentication, bug fixes
- **2.18.0**: Initial webgme-engine fork from webgme/webgme v2.17.0

---

**End of CLAUDE.md**

This guide is maintained for AI assistants. When making changes to the codebase, please update this file to reflect new patterns, conventions, or architectural decisions.
