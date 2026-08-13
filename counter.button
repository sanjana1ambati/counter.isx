import React, { Component } from &quot;react&quot;;
class Counter extends Component {
constructor(props) {
super(props);
this.state = {
count: 0
};
}
increaseCount = () =&gt; {
this.setState({
count: this.state.count + 1
});
};
render() {
return (
&lt;div&gt;
&lt;h1&gt;Counter: {this.state.count}&lt;/h1&gt;
&lt;button onClick={this.increaseCount}&gt;
Increment
&lt;/button&gt;
&lt;/div&gt;
);
}
}
export default Counter;
 App.jsx
import Counter from &quot;./Counter&quot;;
function App() {
return (
&lt;div&gt;
&lt;Counter /&gt;
&lt;/div&gt;
);
}
export default App;
