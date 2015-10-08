# Your first test

Write your tests in `test/e2e/**/` folders

Eg `sample.feature`

````
Feature: As a good developer i want to test my angular app in BDD

Scenario: I want to see the contact page
    Given I am on the "Login"
    When I fill "email" field with "donkeycode@example.org"
    And I fill "password" field with "donkeycode"
    And I click on the button "Login"
    Then I should be redirected on "Home"
````

**Note the sentences `Given I am on the` and `Then I should be redirected` will go / check url and if success change the context to the current page. So your test SHOULD start by a Given I am on **


Declare your pages structures in `support/pages/**/` folders

Eg `Login.js`

**Note the name of the file will be the name used in sentences**

````
'use strict';

module.exports = function Login() {
    return {
        url: "login",
        getButtonByName: function (buttonName) {
            var mapping = {
                "Login": ".btn"
            };

            return mapping[buttonName];
        },
        getFieldByName: function (name) {
            var mapping = {
                "email": 'input[ng-model="login.mail"]',
                "password": 'input[ng-model="login.password"]',
            };

            return mapping[name];
        }
    };
}();
````

See more about page options
See more about built-in sentences


