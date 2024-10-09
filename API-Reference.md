# API Reference for styled-chroma

This page provides a detailed reference for the styled-chroma API.

## Table of Contents

1. [styled](#styled)
2. [css](#css)
3. [createGlobalStyle](#createglobalstyle)
4. [keyframes](#keyframes)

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

```typescript
css`...`: string
```

### Example

```bash
const Container = styled('div')`
  background: black;
  css`
 display: flex;
`
`
```


## createGlobalStyle

A function to create global styles.

### Example

```bash
const GlobalStyle = createGlobalStyle` 
body { 
margin: 0; 
padding: 0; 
font-family: sans-serif; 
}`;
// Usage in your app
<>
<GlobalStyle/>
<App />
</>
```


## keyframes

A helper function to create keyframe animations.

### Syntax

```typescript
keyframes...: Keyframes
```

### Example

```bash
const fadeIn = keyframes` 
from { opacity: 0}; 
to { opacity: 1};
`
const FadeInDiv = styled('div')` 
animation: ${fadeIn} 1s ease-in;
`
```