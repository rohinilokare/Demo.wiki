### React recursive function 

https://coderrocketfuel.com/article/recursion-in-react-render-comments-with-nested-children

2. Passing Data Through Props
<pre>
class Football extends React.Component{
  renderGame(i) {
    return <Game value={i} />;
  }
  render()
    {
      return this.renderGame("Football");
    }
}

class Holiball extends React.Component{
  renderGame(i) {
    return <Game value={i} />
  }
  render(){
    return this.renderGame("Holiball");
  }
}

class Game extends React.Component {
  render() {
    return (
        <button className="btn" onClick={() => alert("Hello")}>
            Hello {this.props.value}
        </button>
    );
  }
}

ReactDOM.render(
  <Football />,
  document.getElementById('root')
);

ReactDOM.render(
  <Holiball />,
  document.getElementById("root2")
);
</pre> 

3 .Making an Interactive Component
<pre>
class Football extends React.Component{
  renderGame(i) {
    return <Game value={i} />;
  }
  render()
    {
      return this.renderGame("Football");
    }
}

class Holiball extends React.Component{
  renderGame(i) {
    return <Game value={i} />
  }
  render(){
    return this.renderGame("Holiball");
  }
}

class Game extends React.Component {
  constructor(props){
    super(props);
    this.state = props;
  }
  render() {
    return (
        <button className="btn" onClick={() => this.setState({value:'X'})}>
            Hello {this.state.value}
        </button>
    );
  }
}

ReactDOM.render(
  <Football />,
  document.getElementById('root')
);

ReactDOM.render(
  <Holiball />,
  document.getElementById("root2")
);
</pre>

