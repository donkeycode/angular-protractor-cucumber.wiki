## Page manipulation

- **Given /^I am on the "([^"]*)"$/** : Let you change the url and page context
- **Given /^I am on the "([^"]*)" of ([a-z0-9]+) "([^"]*)"$/** : Change the page using models to complete url
- **When /^I click on the button "([^"]*)"$/** : click on visible button finded by name using `getButtonByName` method
- **When /^I click on the tab "([^"]*)"$/** : click on visible button finded by name using `getTabByName` method
- **Then /^I should be redirected on "([^"]*)"$/** : check if i was redirected on the good page
- **Then /^I can see "([^"]*)" at line "([^"]*)"$/** : Find field using `getFieldByName` with inside `.like-input span` having text setted in first arg
- **Then /^I can see "([^"]*)" for data "([^"]*)"$/** : check value of an ng-bind finded by `getBindingByName`
- **Then /^I can see text "([^"]*)" at frame "([^"]*)"$/** : check if some text is visible in section found using `getContainerByName`

## Modals manipulation

- **Then /^I see the modal "([^"]*)"$/** : check if body has class `modal-open` and check element given by `getModalElement`
- **Then /^I accept confirm modal$/** : found `'.modal-content button[ng-click="confirm()"]'` and click on

## Data manipulation

- **Given /^I use "([^"]*)" mocked database$/** : Let you load a specific mocked database 

## Form manipulation

TODO

## Table manipulation

TODO


