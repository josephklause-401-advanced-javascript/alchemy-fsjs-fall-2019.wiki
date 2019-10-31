###Five things to know about React (after you know the basics)
1. Component Lifestyle
  * mounting
  * updating
  * unmounting
2. Higher Order Component (HOC)
  * A higher-order component is a function that takes a component and returns a new component.
  * What HOCs allow us to do is abstract shared logic between components into a single overarching component.
  * A good use case for an HOC is authorization. 
3. React State and setState()
4. React Context
  * The React context API allows you to create global context objects that can be given to any component you make. This allows you to share data without having to pass props down all the way through the DOM tree.
5. Stay up to date with React

###this.props.children
* used to display whatever you include between the opening and closing tags when invoking a component.
* So in the rendering of the parent component any code in between <Component> and <Component /> is rendered if Component renders props.children.
* It allows the component to be more reusable since it is decoupled from the actual code inside.

###Lists and 'keys' (array things)
* A “key” is a special string attribute you need to include when creating lists of elements.
* Keys help React identify which items have changed, are added, or are removed. Keys should be given to the elements inside the array to give the elements a stable identity.
* The best way to pick a key is to use a string that uniquely identifies a list item among its siblings.
* You can use item index as a last resort (you can get index in most array functions).
* Keys used within arrays should be unique among their siblings. However they don’t need to be globally unique. We can use the same keys when we produce two different arrays.