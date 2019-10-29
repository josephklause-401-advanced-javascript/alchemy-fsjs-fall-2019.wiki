* Typically, new React apps have a single App component at the very top. However, if you integrate React into an existing app, you might start bottom-up with a small component like Button and gradually work your way to the top of the view hierarchy.
* Props are read only and cannot be changed in component.
* You can use a short circuit to conditionally render a component based on the existence or lack there of or state of props ie 
* if(props && <> <span>props.prop<span/>
* PropTypes: shape!! super useful, and crappy in docs, look up on stack overflow if confused.
* Enzyme: look up docs for specific ways of doing it. Will compare component to enzyme generated snap.