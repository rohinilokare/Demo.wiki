https://gitlab.com/yagnitechdev/so_web
echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf && sudo sysctl -p

error :

An error occurred while installing ovirt-engine-sdk (4.3.0), and Bundler cannot continue.
<pre>
sudo apt-get --assume-yes install gcc libcurl4-openssl-dev libxml2-dev ruby ruby-dev

then run

bundle install
</pre>

**RadioButton ReactJS by using single component**

link : https://magnusbenoni.com/radio-buttons-react/


<pre>
import React, { Component } from 'react';
import { render } from 'react-dom';
import Hello from './Hello';
import './style.css';

class App extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      value: '',
      options: props.options,
    }
    this.handleChange = this.handleChange.bind(this);
    this.handleSubmit = this.handleSubmit.bind(this);
  };

  handleChange(event){
    this.setState({
      value : event.target.value
    });
  }

  handleSubmit(event){
    event.preventDefault();
      if(this.state.value){
        alert(`You chose the ${this.state.value} pizza.`);
      }
      else{
        alert("please select size")
      }
  }

  render() {
    return(<div>
    {this.state.options.map (item=>{
      return(
      <div>
          <input type="radio" name="custom" value={item.text} checked ={this.state.value === item.text } onChange={this.handleChange} />{item.text}
      </div>)
    })
    }
    <button onClick={this.handleSubmit} type="submit">Choose Your pizza size</button>
    </div>
    );
  }
}

const Options = [
  {
    text: "Small"
  },
  {
    text: "Medium"
  },
  {
    text: "Large"
  }
]

render(<App options={Options} />, document.getElementById('root'));
</pre>

**RadioButton in reactJS by using 2 components**
<pre>
import React, { Component } from 'react';
import { render } from 'react-dom';
import Hello from './Hello';
import './style.css';
import './RadioButton.js'

//Radio component
class RadioButton extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      value: '',
      options: props.options,
    }
    this.handleChange = this.handleChange.bind(this);
    this.handleSubmit = this.handleSubmit.bind(this);
  };

  handleChange(event){
    this.setState({
      value : event.target.value
    });
  }

  handleSubmit(event){
    event.preventDefault();
      if(this.state.value){
        alert(`You chose the ${this.state.value} pizza.`);
      }
      else{
        alert("please select size")
      }
  }

  render() {
    return(<div>
    {this.state.options.map (item=>{
      return(
      <div>
          <input type="radio" name="custom" value={item.text} checked ={this.state.value === item.text } onChange={this.handleChange} />{item.text}
      </div>)
    })
    }
      <button onClick={this.handleSubmit} type="submit">Choose Your pizza size</button>
    </div>
    );
  }
}


// App Component 
class App extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      value: '',
      options: props.options,
    }
  }
  render(){
    return(
      <div>
      <p>Select your pizza size </p>
      <RadioButton options= {this.state.options} />
      </div>);
  }
  }


const Options = [
  {
    text: "Small"
  },
  {
    text: "Medium"
  },
  {
    text: "Large"
  }
]

render(<App options={Options} />, document.getElementById('root'));
</pre>