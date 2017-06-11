Tumblbug's front-end engineers and designers are recently templating components using [Styled-components](https://www.styled-components.com/). It is one of JavaScript-based libraries changing the way you write CSS.

## Why Styled Components?
This will seem counter-intuitive for both of designers and engineers, since you are no longer styling components based on their class or HTML element. Instead, you can define styled components that possesses their own encapsulated styles, which means we are **getting rid of CSS classes as an intermediary step** between the component and its styles. This helps handle the CSS complexity.<br />

Also, with no-classes philosophy, you're **using of props over classes** when it comes to customizing the behavior of a component. This helps you clean up the React components by keeping all CSS and HTML-driven implementation details.


## Writing Components
### Import Modules
Import `styled` to apply styled-components to your components.
```javascript
import styled from 'styled-components';
```
You might want to use other functions such as `keyframes`, `css` and so on.
```javascript
import styled, { keyframes } from 'styled-components';
```

### CSS
Use css code under annotation of `/* Sytle */`. 
```javascript
import styled from 'styled-components';

/* Styled */
const RewardHeader = styled.div`
  color: #757575;
  font-size: 1rem;
  font-weight: bold;
`;

export default () => (
  <RewardHeader>HELLO REWARD!</RewardHeader>
);
```