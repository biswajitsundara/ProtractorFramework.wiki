Protractor supports Java Script by default so this basic example is going to be on Protractor + Java Script. 

## Project Structure
* Create an empty folder titled "Protractor Basics"
* Then open the folder in visual studio
* Create a new file "hello.js"
* Create a new file "conf.js"

## hello.js
This is the file where we need to write the protractor script
<pre>
describe('angularjs homepage', function() {
    it('should greet the named user', function() {
      // Load the AngularJS homepage.
      browser.get('http://www.angularjs.org');
  
      // Find the element with ng-model matching 'yourName' - this will
      // find the <input type="text" ng-model="yourName"/> element - and then
      // type 'Biswajit' into it.
      element(by.model('yourName')).sendKeys('Biswajit');
  
      // Find the element with binding matching 'yourName' - this will
      // find the Hello {{yourName}}! element.
      var greeting = element(by.binding('yourName'));
  
      // Assert that the text element has the expected value.
      // Protractor patches 'expect' to understand promises.  
      expect(greeting.getText()).toEqual('Hello Biswajit!');

      
      //Pause for sometime to see manually
      browser.sleep(10000);
      
    });
  });
</pre>

## conf.js
This is the runner/config file to run protractor scripts
<pre>
exports.config = {
    seleniumAddress: 'http://localhost:4444/wd/hub',
    specs: ['hello.js'],
    capabilities: {
      browserName: 'chrome'
    }
  };
</pre>

## Run the script
### Start Selenium Server
First we need to start the selenium server. Create a new terminal in visual studio and then run the command 
`webdriver-manager start`
### Run the Configuration file
Then run the protractor config file. Create another terminal and run the command `protractor conf.js`