This project uses Prettier to maintain consistent code formatting across the codebase. Prettier is already configured and ready to use with predefined settings.

## Getting Started

### The .prettierrc
Create a .prettierrc in the root folder of the project. These will serve as the default settings we will be using in order to maintain consistent code formatting between developers.

```
{
  "semi": true,
  "singleQuote": false,
  "tabWidth": 2,
  "useTabs": false,
  "trailingComma": "es5",
  "bracketSpacing": true,
  "bracketSameLine": false,
  "arrowParens": "always",
  "printWidth": 80,
  "endOfLine": "auto",
  "quoteProps": "as-needed"
}
```

### Available scripts

**Format All Files**

To format all files in the project:
`npm run format`

**Check Formatting**

To check if files are properly formatted without making changes: `npm run format:check`