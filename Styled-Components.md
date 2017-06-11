Tumblbug's front-end engineers and designers are recently templating components using [Styled-components](https://www.styled-components.com/). It is one of JavaScript-based libraries changing the way of writing CSS.

## Why Styled Components?
This will seem counter-intuitive for both of designers and engineers, since we are no longer styling components based on their class or HTML element. Instead, we can define styled components that possesses their own encapsulated styles, which means we are **getting rid of CSS classes as an intermediary step** between the component and its styles. This helps handle the CSS complexity.<br />

Also, with no-classes philosophy, we're **using of props over classes** when it comes to customizing the behavior of a component. This helps we clean up the React components by keeping all CSS and HTML-driven implementation details.



## Styling Components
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
Write CSS code under annotation of `/* Styled */`.
```javascript
import styled from 'styled-components';

/* Styled */
const Reward = styled.div`
  color: #757575;
  font-size: 1rem;
  font-weight: bold;
`;

export default () => (
  <Reward>HELLO REWARD!</Reward>
);

```

Follow the structure writing CSS that enhances code readability for co-workers. Write attributes following below sequence. It would be good making line break between the attributes
```javascript
const CssCodeOrder = styled.div`
 // 1. Layout (display, position...)
  display: flex;
  align-items: center;

 // 2. Margin, Padding
  margin-bottom: 1rem;
  padding: 2rem;

 // 3. style attributes
  height: 300px;
  width: 100%;
  boder: 1px solid #757575;
  background-color: #eee;

 // 4. font attributes
  color: #000;
  font-size: 1rem;
  line-height: 1.75;
`;
```


### Media query
Tumblbug's desktop breakpoint is `1080px`. Build mobile view first, and then consider desktop environment using `min-width` in styles. Here's quick example.

```javascript
const Box = styled.div`
  width: 100%;
  display: flex;
  align-items: flex-start;

  @media (min-width: 1080px) {
    width: 50%;
    align-items: center;
  }
`;
```



## Common Components
If a component would be used over and over, create common component in `components` > `styled` folder. Then, import the component applying props on working page.
```javascript
import Button from 'components/styled/Button';
import sui from 'lib/sui';

export default () => (
  <Button primary fluid>
    <i className={sui('check icon')} /> 
    저장하기
  </Button>
);
```



## Code Style
We are currently using [JsPrettier](https://packagecontrol.io/packages/JsPrettier). Install prettier globally using `yarn` and apply to your text editor. Make sure you apply to the code before you commit changes.
```javascript
yarn global add prettier
```



## Used Page
Throughout all tumblbug site, the pages using styled-components are below (2017.06).

```
├── components                         
│   ├── FrontPage       # Current home
│   ├── Header          # Navigation (Discover, MyPage, SiteHeader)
│   ├── Project         # All components in Project page
│   └── Projects        # Projects, Category page
```

