## Component styles

We use [styled-components](https://styled-components.com/) for style. It generate scoped classes base on rules we define.

For each component we follow this pattern:

```jsx
|--component-folder-name
  |--ComponentName.jsx
  |--style.js
```

The `style.js` should import `styled-components` as:

```js
import styled from 'styled-components'
```

Then you can create all your component and export them.

```js
export const Container = styled.div`
  background: red;
`
```