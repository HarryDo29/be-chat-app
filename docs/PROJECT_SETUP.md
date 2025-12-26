# 🛠️ Hướng Dẫn Setup Project NestJS Microservices

Tài liệu này hướng dẫn cách thiết lập một project NestJS Microservices với đầy đủ các công cụ development.

## 📋 Mục Lục

- [1. Khởi tạo Project](#1-khởi-tạo-project)
- [2. Cấu hình Prettier](#2-cấu-hình-prettier)
- [3. Cấu hình ESLint](#3-cấu-hình-eslint)
- [4. Cấu hình EditorConfig](#4-cấu-hình-editorconfig)
- [5. Cấu hình Husky + Lint-staged](#5-cấu-hình-husky--lint-staged)
- [6. Cấu hình Commitlint](#6-cấu-hình-commitlint)
- [7. Cấu hình VSCode](#7-cấu-hình-vscode)
- [8. Các file khác](#8-các-file-khác)
- [9. Scripts](#9-scripts)

---

## 1. Khởi tạo Project

```bash
# Tạo NestJS monorepo
npx @nestjs/cli new project-name
cd project-name

# Chuyển sang monorepo mode
nest generate app api-gateway
```

---

## 2. Cấu hình Prettier

### Cài đặt

```bash
npm install -D prettier eslint-config-prettier eslint-plugin-prettier
```

### `.prettierrc`

```json
{
  "singleQuote": true,
  "trailingComma": "all",
  "printWidth": 100,
  "tabWidth": 2,
  "semi": true,
  "arrowParens": "always",
  "endOfLine": "lf",
  "bracketSpacing": true,
  "useTabs": false,
  "quoteProps": "as-needed",
  "bracketSameLine": false,
  "proseWrap": "preserve"
}
```

### `.prettierignore`

```
# Dependencies
node_modules/

# Build output
dist/
build/
coverage/

# Package manager
package-lock.json
yarn.lock
pnpm-lock.yaml

# IDE
.idea/
.vscode/

# Misc
*.min.js
*.min.css
```

---

## 3. Cấu hình ESLint

### Cài đặt

```bash
npm install -D eslint @eslint/js @eslint/eslintrc typescript-eslint globals
```

### `eslint.config.mjs`

```javascript
// @ts-check
import eslint from '@eslint/js';
import eslintPluginPrettierRecommended from 'eslint-plugin-prettier/recommended';
import globals from 'globals';
import tseslint from 'typescript-eslint';

export default tseslint.config(
  // Global ignores
  {
    ignores: [
      'eslint.config.mjs',
      'node_modules/**',
      'dist/**',
      'build/**',
      'coverage/**',
      '**/*.js',
      '**/*.d.ts',
    ],
  },

  // Base configs
  eslint.configs.recommended,
  ...tseslint.configs.recommendedTypeChecked,
  eslintPluginPrettierRecommended,

  // TypeScript files configuration
  {
    files: ['**/*.ts'],
    languageOptions: {
      globals: {
        ...globals.node,
        ...globals.jest,
      },
      sourceType: 'module',
      parserOptions: {
        projectService: true,
        tsconfigRootDir: import.meta.dirname,
      },
    },
    rules: {
      // TypeScript specific
      '@typescript-eslint/no-explicit-any': 'warn',
      '@typescript-eslint/no-unused-vars': [
        'error',
        {
          argsIgnorePattern: '^_',
          varsIgnorePattern: '^_',
          caughtErrorsIgnorePattern: '^_',
        },
      ],
      '@typescript-eslint/explicit-function-return-type': 'off',
      '@typescript-eslint/explicit-module-boundary-types': 'off',
      '@typescript-eslint/no-floating-promises': 'error',
      '@typescript-eslint/no-unsafe-argument': 'warn',
      '@typescript-eslint/no-unsafe-assignment': 'warn',
      '@typescript-eslint/no-unsafe-member-access': 'warn',
      '@typescript-eslint/no-unsafe-call': 'warn',
      '@typescript-eslint/no-unsafe-return': 'warn',
      '@typescript-eslint/require-await': 'error',
      '@typescript-eslint/no-misused-promises': [
        'error',
        {
          checksVoidReturn: false,
        },
      ],
      '@typescript-eslint/consistent-type-imports': [
        'error',
        {
          prefer: 'type-imports',
          fixStyle: 'inline-type-imports',
        },
      ],

      // General
      'no-console': 'warn',
      'no-debugger': 'error',
      'no-duplicate-imports': 'error',
      'no-unused-expressions': 'error',
      'prefer-const': 'error',
      eqeqeq: ['error', 'always'],
      curly: ['error', 'all'],

      // Prettier
      'prettier/prettier': [
        'error',
        {
          endOfLine: 'lf',
        },
      ],
    },
  },

  // Test files - more relaxed rules
  {
    files: ['**/*.spec.ts', '**/*.test.ts', '**/test/**/*.ts'],
    rules: {
      '@typescript-eslint/no-explicit-any': 'off',
      '@typescript-eslint/no-unsafe-assignment': 'off',
      '@typescript-eslint/no-unsafe-member-access': 'off',
      '@typescript-eslint/no-unsafe-call': 'off',
      '@typescript-eslint/no-unsafe-argument': 'off',
      'no-console': 'off',
    },
  },
);
```

---

## 4. Cấu hình EditorConfig

### `.editorconfig`

```ini
# EditorConfig helps maintain consistent coding styles
# https://editorconfig.org

root = true

[*]
charset = utf-8
end_of_line = lf
indent_size = 2
indent_style = space
insert_final_newline = true
trim_trailing_whitespace = true

[*.md]
trim_trailing_whitespace = false

[*.{yml,yaml}]
indent_size = 2

[Makefile]
indent_style = tab
```

---

## 5. Cấu hình Husky + Lint-staged

### Cài đặt

```bash
npm install -D husky lint-staged

# Khởi tạo Husky
npx husky init
```

### Tạo hook `pre-commit`

```bash
echo 'npx lint-staged' > .husky/pre-commit
chmod +x .husky/pre-commit
```

### `.lintstagedrc.js`

```javascript
module.exports = {
  '*.ts': ['eslint --fix', 'prettier --write'],
  '*.{json,md,yml,yaml}': ['prettier --write'],
};
```

### Thêm script vào `package.json`

```json
{
  "scripts": {
    "prepare": "husky"
  }
}
```

---

## 6. Cấu hình Commitlint

### Cài đặt

```bash
npm install -D @commitlint/cli @commitlint/config-conventional
```

### Tạo hook `commit-msg`

```bash
echo 'npx --no -- commitlint --edit $1' > .husky/commit-msg
chmod +x .husky/commit-msg
```

### `commitlint.config.js`

```javascript
module.exports = {
  extends: ['@commitlint/config-conventional'],
  rules: {
    'type-enum': [
      2,
      'always',
      [
        'feat', // New feature
        'fix', // Bug fix
        'docs', // Documentation only changes
        'style', // Changes that do not affect the meaning of the code
        'refactor', // A code change that neither fixes a bug nor adds a feature
        'perf', // A code change that improves performance
        'test', // Adding missing tests or correcting existing tests
        'build', // Changes that affect the build system or external dependencies
        'ci', // Changes to CI configuration files and scripts
        'chore', // Other changes that don't modify src or test files
        'revert', // Reverts a previous commit
        'wip', // Work in progress
      ],
    ],
    'type-case': [2, 'always', 'lower-case'],
    'type-empty': [2, 'never'],
    'subject-empty': [2, 'never'],
    'subject-full-stop': [2, 'never', '.'],
    'subject-case': [0], // Disable to allow Vietnamese
    'header-max-length': [2, 'always', 100],
    'body-max-line-length': [2, 'always', 200],
  },
};
```

### Ví dụ Commit Messages

```bash
# ✅ Đúng format
git commit -m "feat: thêm chức năng đăng nhập"
git commit -m "fix: sửa lỗi validate email"
git commit -m "refactor: tái cấu trúc auth service"
git commit -m "docs: cập nhật README"

# ❌ Sai format
git commit -m "Thêm chức năng đăng nhập"  # Thiếu type
git commit -m "feat: Thêm chức năng."     # Có dấu chấm cuối
```

---

## 7. Cấu hình VSCode

### `.vscode/settings.json`

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit",
    "source.organizeImports": "never"
  },
  "eslint.validate": ["typescript"],
  "typescript.preferences.importModuleSpecifier": "relative",
  "typescript.updateImportsOnFileMove.enabled": "always",
  "files.eol": "\n",
  "files.insertFinalNewline": true,
  "files.trimTrailingWhitespace": true,
  "[typescript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[json]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[jsonc]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[markdown]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode",
    "editor.trimTrailingWhitespace": false
  }
}
```

### `.vscode/extensions.json`

```json
{
  "recommendations": [
    "esbenp.prettier-vscode",
    "dbaeumer.vscode-eslint",
    "editorconfig.editorconfig"
  ]
}
```

---

## 8. Các file khác

### `.nvmrc`

```
22
```

### `.gitignore`

```gitignore
# compiled output
/dist
/node_modules
/build

# Logs
logs
*.log
npm-debug.log*
pnpm-debug.log*
yarn-debug.log*
yarn-error.log*
lerna-debug.log*

# OS
.DS_Store
Thumbs.db

# Tests
/coverage
/.nyc_output

# IDEs and editors
/.idea
.project
.classpath
.c9/
*.launch
.settings/
*.sublime-workspace

# IDE - VSCode
.vscode/*
!.vscode/settings.json
!.vscode/tasks.json
!.vscode/launch.json
!.vscode/extensions.json

# dotenv environment variable files
.env
.env.*
!.env.example

# temp directory
.temp
.tmp

# Runtime data
pids
*.pid
*.seed
*.pid.lock

# Diagnostic reports
report.[0-9]*.[0-9]*.[0-9]*.[0-9]*.json

# Husky
.husky/_

# Cache
.cache
.eslintcache
*.tsbuildinfo

# Docker
docker-compose.override.yml
```

---

## 9. Scripts

### `package.json` scripts

```json
{
  "scripts": {
    "build": "nest build",
    "format": "prettier --write \"apps/**/*.ts\"",
    "format:check": "prettier --check \"apps/**/*.ts\"",
    "start": "nest start",
    "start:dev": "nest start --watch",
    "start:debug": "nest start --debug --watch",
    "start:prod": "node dist/apps/api-gateway/main",
    "lint": "eslint \"{src,apps,libs,test}/**/*.ts\"",
    "lint:fix": "eslint \"{src,apps,libs,test}/**/*.ts\" --fix",
    "test": "jest",
    "test:watch": "jest --watch",
    "test:cov": "jest --coverage",
    "prepare": "husky",
    "precommit": "lint-staged",
    "commitlint": "commitlint --edit"
  }
}
```

---

## 📝 Quick Setup Checklist

```bash
# 1. Install dependencies
npm install -D \
  prettier eslint-config-prettier eslint-plugin-prettier \
  eslint @eslint/js @eslint/eslintrc typescript-eslint globals \
  husky lint-staged \
  @commitlint/cli @commitlint/config-conventional

# 2. Initialize Husky
npx husky init

# 3. Create Husky hooks
echo 'npx lint-staged' > .husky/pre-commit
echo 'npx --no -- commitlint --edit $1' > .husky/commit-msg
chmod +x .husky/pre-commit .husky/commit-msg

# 4. Create config files (copy từ hướng dẫn trên)
# - .prettierrc
# - .prettierignore
# - eslint.config.mjs
# - .editorconfig
# - .lintstagedrc.js
# - commitlint.config.js
# - .vscode/settings.json
# - .vscode/extensions.json
# - .nvmrc
# - .gitignore

# 5. Update package.json scripts

# 6. Test
npm run lint
npm run format:check
```

---

## 🔧 Troubleshooting

### ESLint báo lỗi `no-floating-promises`

Thêm `void` trước function call:

```typescript
// ❌ Lỗi
bootstrap();

// ✅ Đúng
void bootstrap();
```

### Prettier conflict với ESLint

Đảm bảo `eslint-config-prettier` được cài đặt và config Prettier là cuối cùng trong ESLint config.

### Husky không chạy

```bash
# Chạy lại prepare script
npm run prepare

# Kiểm tra quyền
chmod +x .husky/pre-commit .husky/commit-msg
```

---

**Author:** Auto-generated
**Last Updated:** December 2024
