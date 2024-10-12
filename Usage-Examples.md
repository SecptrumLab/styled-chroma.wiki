# Usage Examples for styled-chroma

This page provides various examples of how to use styled-chroma in your projects. These examples demonstrate how to create styled components and use custom props.

## Basic Usage

### Styling a Button

```typescript
import { styled } from 'styled-chroma';

const Button = styled('button')`
  background-color: blue;
  color: white;
  padding: 10px 20px;
  border: none;
  border-radius: 4px;
`;

// Usage
<Button>Click me</Button>
```

### Using Custom Props

```typescript
import { styled } from "styled-chroma";

interface ButtonTypes {
  primary?: boolean;
}

const Button = styled<ButtonTypes>('button')`
  background-color: ${props => props.primary ? 'blue' : 'gray'};
  color: white;
  padding: 10px 20px;
  border: none;
  border-radius: 4px;
`;

// Usage
<Button>Normal Button</Button>
<Button primary>Primary Button</Button>
```

## Advanced Usage

### Extending Styles

```typescript
const BaseButton = styled('button')`
  padding: 10px 20px;
  border: none;
  border-radius: 4px;
`;

const PrimaryButton = styled(BaseButton)`
  background-color: blue;
  color: white;
`;

const SecondaryButton = styled(BaseButton)`
  background-color: gray;
  color: black;
`;
```

### Conditional Styling

```typescript
import { styled } from "styled-chroma"

interface BoxProps {
  variant: 'success' | 'error' | 'warning';
}

const Box = styled<BoxProps>('div')`
  padding: 20px;
  border-radius: 4px;
  ${props => {
    switch (props.variant) {
      case 'success':
        return 'background-color: green; color: white;';
      case 'error':
        return 'background-color: red; color: white;';
      case 'warning':
        return 'background-color: yellow; color: black;';
      default:
        return '';
    }
  }}
`;

// Usage
<Box variant="success">Success message</Box>
<Box variant="error">Error message</Box>
<Box variant="warning">Warning message</Box>
```

### Passing Attributes

```typescript
const Input = styled('input')`
  padding: 10px;
  border: 1px solid gray;
  border-radius: 4px;
`;

// Usage
<Input type="text" placeholder="Enter your name" />
```

> **Note:** To add custom props to an existing component, you'll need to extend its props.

### Example

```typescript
import { styled } from "styled-chroma";
import { ComponentProps } from "react";

const CustomComponent = ({
  className,
  children,
}: {
  className?: string;
  children: React.ReactNode;
}) => <div className={className}>{children}</div>;

// Use ComponentProps to inherit props from the custom component.
// Only extend props when adding style to an existing component.
interface StyledCustomComponentProps
  extends ComponentProps<typeof CustomComponent> {
  backgroundColor?: string;
}

const StyledCustomComponent = styled<StyledCustomComponentProps>(
  CustomComponent
)`
  background-color: ${(props) => props.backgroundColor || "white"};
  padding: 20px;
`;

// Usage
<StyledCustomComponent backgroundColor="lightblue">
  Custom styled component
</StyledCustomComponent>;
```

* Alternatively, import the element props directly from styled-chroma.

```typescript
import { styled, DivProps } from "styled-chroma";

const CustomComponent = ({
  className,
  children,
}: {
  className?: string;
  children: React.ReactNode;
}) => <div className={className}>{children}</div>;

// Only extend props when adding style to an existing component.
interface StyledCustomComponentProps extends DivProps  {
  backgroundColor?: string;
}

const StyledCustomComponent = styled<StyledCustomComponentProps>(
  CustomComponent
)`
  background-color: ${(props) => props.backgroundColor || "white"};
  padding: 20px;
`;

// Usage
<StyledCustomComponent backgroundColor="lightblue">
  Custom styled component
</StyledCustomComponent>;
```


These examples showcase various ways to use styled-chroma for styling components. Remember to import the library correctly in your projects and refer to the [[API Reference]] for detailed information on all available options.

For more advanced usage or specific questions, feel free to [open an issue](https://github.com/SecptrumLab/styled-chroma/issues) on our GitHub repository.