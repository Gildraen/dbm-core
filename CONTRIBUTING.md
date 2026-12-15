# Contributing to Discord Bot Core

Thank you for your interest in contributing to Discord Bot Core! This document provides guidelines and information for contributors.

## 🤝 Code of Conduct

By participating in this project, you agree to abide by our code of conduct:

- Be respectful and inclusive
- Welcome newcomers and help them learn
- Provide constructive feedback
- Focus on the community and project goals

## 🚀 Getting Started

### Prerequisites

- Node.js 22+ LTS
- Yarn package manager
- Git
- Basic knowledge of TypeScript and Clean Architecture

### Development Setup

#### Dev Container

The Dev Container uses the shared
[Gildraen developer setup](https://github.com/Gildraen/dx-dev-feature) to
provide Go Task, `dx-mcp`, and the shared agent and tool resources. It retains
this project's Node.js and Yarn configuration. Rebuild the container after
changing its configuration; building it requires access to GHCR and GitHub.
GitHub CLI authentication is stored locally in `.devcontainer/.gh/` and must
not be committed. Running the GitHub MCP server with `dx-mcp github` also
requires access to Docker.

#### Local Setup

1. **Fork the repository**

   ```bash
   # Fork on GitHub, then clone your fork
   git clone https://github.com/YOUR_USERNAME/discord-bot-modules-core.git
   cd discord-bot-modules-core
   git submodule update --init --recursive
   ```

   The pinned [DX agents](https://github.com/Gildraen/dx-agents) provide shared
   instructions, agents, and skills. See [AGENTS.md](AGENTS.md) for the
   bootstrap. The Dev Container initializes the submodule and configures
   `DX_AGENTS_HOME` for editor sessions; other clients must set it themselves.
   VS Code discovery settings depend on the client version.

2. **Install dependencies**

   ```bash
   yarn install
   ```

3. **Create a branch**

   ```bash
   git checkout -b feature/your-feature-name
   # or
   git checkout -b fix/your-bug-fix
   ```

4. **Make your changes**
   - Follow the coding standards (see below)
   - Add tests for new functionality
   - Update documentation as needed

5. **Test your changes**

   ```bash
   yarn test
   yarn lint:check
   yarn build
   ```

6. **Commit and push**

   ```bash
   git add .
   git commit -m "feat: add amazing feature"
   git push origin feature/your-feature-name
   ```

7. **Create a Pull Request**
   - Use the PR template
   - Provide clear description of changes
   - Link related issues

### Task commands

With Go Task 3.53.1 or later and the project dependencies installed, run
`task validate` to lint, test, and build. The individual commands are
`task lint`, `task test`, and `task build`.

The Taskfile includes the versioned
[DX tools](https://github.com/Gildraen/dx-tools). Allow its remote host before
running Task:

```bash
export TASK_REMOTE_TRUSTED_HOSTS=github.com
task --list
```

The shared `task dx:doctor` checks the tools directory, and
`task dx:mcp:github` runs the GitHub MCP launcher when `dx-mcp` and Docker are
available. These tools are optional for the project validation commands.

## 📝 Coding Standards

Dependency updates use the shared
[Renovate preset](https://github.com/Gildraen/renovate-config). Patch and minor
updates are configured for manual review rather than automatic merging.
Renovate must be installed on the repository for this configuration to run.

### Architecture Principles

Follow **Clean Architecture** patterns:

- **Domain Layer**: Core business logic (no external dependencies)
- **Application Layer**: Use cases and orchestration
- **Infrastructure Layer**: External concerns (database, CLI, APIs)

### TypeScript Guidelines

- Use strict TypeScript settings
- Prefer explicit types over `any`
- Use interfaces for extensibility
- Export types and interfaces properly

### File Organization

```
src/
├── domain/           # Core business logic
│   ├── interface/    # Domain interfaces
│   ├── types/        # Domain types
│   └── config/       # Configuration schemas
├── application/      # Use cases
│   └── useCase/      # Application services
└── infrastructure/   # External integrations
    ├── repository/   # Data access
    └── cli/          # Command line tools
```

### Naming Conventions

- **Files**: PascalCase for classes (`ConfigManager.ts`)
- **Interfaces**: PascalCase with Interface suffix (`ModuleInterface.ts`)
- **Types**: PascalCase (`OperationResult.ts`)
- **Variables**: camelCase (`migrationContext`)
- **Constants**: UPPER_SNAKE_CASE (`DEFAULT_CONFIG`)

### Import/Export Patterns

```typescript
// Use path mapping
import { ModuleInterface } from "app/domain/interface/ModuleInterface.js";

// Group imports: external, then internal
import { PrismaClient } from "@prisma/client";
import { ConfigManager } from "app/domain/config/ConfigManager.js";

// Prefer named exports
export { ConfigManager };
export type { ModuleInterface };
```

## 🧪 Testing Guidelines

### Testing Philosophy

- **Unit Tests**: Domain and application logic
- **Integration Tests**: Infrastructure components
- **Path-Agnostic**: Use regex patterns for file path matching
- **Mock External Dependencies**: Database, file system, APIs

### Test Structure

```typescript
describe("ComponentName", () => {
  let component: ComponentName;
  let mockDependency: jest.Mocked<Dependency>;

  beforeEach(() => {
    mockDependency = createMockDependency();
    component = new ComponentName(mockDependency);
  });

  describe("methodName", () => {
    it("should handle successful case", () => {
      // Arrange
      const input = createTestInput();

      // Act
      const result = component.methodName(input);

      // Assert
      expect(result).toEqual(expectedOutput);
    });

    it("should handle error case", () => {
      // Test error scenarios
    });
  });
});
```

### Test Coverage

- Maintain high coverage for critical business logic
- Focus on edge cases and error conditions
- Use descriptive test names

## 📋 Commit Guidelines

Use **Conventional Commits** format:

```
<type>(<scope>): <description>

[optional body]
[optional footer(s)]
```

### Types

- **feat**: New feature for the user
- **fix**: Bug fix for the user
- **refactor**: Code change that neither fixes a bug nor adds a feature
- **docs**: Documentation changes
- **test**: Adding or updating tests
- **chore**: Maintenance tasks (deps, build, etc.)
- **perf**: Performance improvements

### Scopes

- **migration**: Migration system functionality
- **config**: Configuration management
- **module**: Module loading and management
- **repository**: Data access layer
- **cli**: Command line interfaces
- **workflow**: GitHub Actions workflows

### Examples

```bash
feat(migration): add rollback functionality for failed migrations
fix(config): resolve environment variable validation error
refactor(repository): implement repository pattern with dependency injection
docs(readme): update installation instructions
test(usecase): add unit tests for StartMigration use case
```

## 🔍 Pull Request Guidelines

### Release Strategy

We use **merge commits** (not squash) to preserve community contributions and development history.

#### Why Merge Commits?
- 🏆 **Proper attribution**: Every contributor gets credit for their individual commits
- 📚 **Educational value**: Community can learn from the development process
- 🐛 **Better debugging**: Individual commits help identify when issues were introduced
- 🤝 **Community recognition**: All contributions remain visible in git history
- 📊 **Contribution graphs**: Contributors get proper credit in GitHub metrics

#### Commit Quality Requirements
- **Atomic commits**: Each commit should represent one logical change
- **Clear messages**: Use conventional commit format consistently
- **Clean history**: Squash only trivial commits locally (typo fixes, review feedback)
- **Meaningful progression**: Commits should tell the story of your development

### Before Submitting

- [ ] Each commit has a clear, conventional commit message
- [ ] Commits are atomic (one logical change per commit)
- [ ] No "fix typo" or "address review" commits (squash these locally)
- [ ] Code follows project conventions
- [ ] Tests are added for new features
- [ ] All tests pass locally (`yarn test`)
- [ ] Linting passes (`yarn lint:check`)
- [ ] Project builds successfully (`yarn build`)
- [ ] Documentation is updated
- [ ] No merge conflicts with main branch

### PR Description Template

```markdown
## Description

Brief description of the changes and motivation.

## Type of Change

- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update
- [ ] Refactoring (no functional changes)

## Testing

- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] All tests pass (`yarn test`)
- [ ] Manual testing performed

## Quality Checklist

- [ ] Conventional commit messages used
- [ ] Code follows project architecture (Clean Architecture)
- [ ] TypeScript strict mode compliance
- [ ] Documentation updated (if applicable)
- [ ] Examples updated (if applicable)

## Breaking Changes (if applicable)

Describe any breaking changes and migration steps needed.

## Screenshots/Examples (if applicable)

Add screenshots, code examples, or output to help explain your changes.

## Related Issues

Closes #123
Related to #456
```

## 🐛 Bug Reports

When reporting bugs, please include:

1. **Description**: Clear description of the issue
2. **Steps to Reproduce**: Minimal steps to reproduce the behavior
3. **Expected Behavior**: What you expected to happen
4. **Actual Behavior**: What actually happened
5. **Environment**:
   - Node.js version
   - Operating system
   - Package version
6. **Additional Context**: Screenshots, logs, etc.

## 💡 Feature Requests

When requesting features:

1. **Problem**: Describe the problem you're trying to solve
2. **Solution**: Describe the solution you'd like
3. **Alternatives**: Describe alternatives you've considered
4. **Use Case**: Provide specific use cases
5. **Implementation**: If you have ideas about implementation

## 🎯 Areas for Contribution

### High Priority

- [ ] Additional CLI features and options
- [ ] More comprehensive error handling
- [ ] Performance optimizations
- [ ] Integration with popular Discord libraries
- [ ] Documentation improvements

### Good First Issues

- [ ] Add more configuration validation rules
- [ ] Improve error messages
- [ ] Add more examples to documentation
- [ ] Enhance test coverage
- [ ] Fix typos and improve clarity

## 📞 Getting Help

- **GitHub Issues**: For bugs and feature requests
- **GitHub Discussions**: For questions and general discussion
- **Discord**: Join our Discord server for real-time help

## 🙏 Recognition

Contributors will be recognized in:

- README.md contributors section
- Release notes for significant contributions
- GitHub contributors page

Thank you for contributing to Discord Bot Core! 🎉
