# API Reference for styled-chroma

This page provides a detailed reference for the styled-chroma API.

## Table of Contents

1. [styled](#styled)
2. [css](#css)
3. [createGlobalStyle](#createglobalstyle)
5. [ThemeProvider](#themeprovider)

## styled

The main function to create styled components.

### Syntax

 ```typescript
 styled<Element, Props>(element: Element): StyledComponent<Element, Props>
 ```


### Parameters

- `element`: The base element to style. This can be an HTML element string (e.g., `'div'`, `'button'`) or a React component.

### Returns

Returns a function that accepts a template literal with CSS rules.

### Example

```typescript

const Button = styled<'button', { primary?: boolean }>('button')`
  background-color: ${({props}) => props.primary ? 'blue' : 'gray'};
  color: white;
  padding: 10px 20px;
`;
```

## css

A helper function to generate CSS from a template literal.

### Syntax
***Note:*** css api is not available yet

## ThemeProvider

A component to provide theme values to styled components.

### Syntax

```typescript
 <ThemeProvider theme={theme}>{children}</ThemeProvider>
```

### Props

- `theme`: An object containing theme values.

### Example

```typescript
const theme = {
colors: {
primary: 'blue',
secondary: 'gray',
},
};

 <ThemeProvider theme={theme}>
<App />
</ThemeProvider>
```


## Accessing Props and Theme

Within a styled component, you can access props and theme values:
```bash
const ThemedButton = styled<'button', { secondary?: boolean }>('button') background-color: 
${props => props.secondary ? props.theme.colors.secondary : props.theme.colors.primary }; 
color: white; padding: 10px 20px;;
```
