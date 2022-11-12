## Crear página

### Descripción

Permite crear una página con contenido y publicarla 

### Responsable

* Camilo Tafur
* Ivan Rodriguez
  
### Escenarios de prueba

1. Crear una página con título y contenido
2. Crear una página con título, contenido e imágen de portada

### Herramientas

#### Kraken

##### properties.json

```json
{
  "LOGIN_URL": "http://localhost:2368/ghost/#/signin",
  "USERNAME": "dc.tafur10@uniandes.edu.co",
  "PASSWORD": "MISW202216",
  "NEW_PASSWORD": "MISW202215",
  "WRONG_PASSWORD": "WRONGPASSWORD"
}
```

##### create_page.feature

```feature
Feature: Create page

  @user1 @web
  Scenario: As an administrator user I want to create a page
    Given I navigate to page "<LOGIN_URL>"
    And I wait for 3 seconds
    When I enter email "<USERNAME>"
    And I wait for 1 seconds
    When I enter password "<PASSWORD>"
    And I wait for 1 seconds
    When I click the login button
    And I wait for 3 seconds
    When I click the page menu item
    And I wait for 1 seconds
    When I click the new page button
    And I wait for 1 seconds
    When I enter the title "My first page title"
    And I wait for 1 seconds
    When I click the page body editor
    And I wait for 1 seconds
    When I enter the body "My first page body"
    And I wait for 1 seconds
    When I click the publish button
    And I wait for 1 seconds
    When I click the continue button
    And I wait for 1 seconds
    When I click the confirm button
    And I wait for 3 seconds
    Then I see the success page creation message

  @user2 @web
  Scenario: As an administrator user I want to create a page with a feature image
    Given I navigate to page "<LOGIN_URL>"
    And I wait for 3 seconds
    When I enter email "<USERNAME>"
    And I wait for 1 seconds
    When I enter password "<PASSWORD>"
    And I wait for 1 seconds
    When I click the login button
    And I wait for 3 seconds
    When I click the page menu item
    And I wait for 1 seconds
    When I click the new page button
    And I wait for 1 seconds
    When I click the add feature image button from Unsplash
    And I wait for 10 seconds
    When I select the first image
    And I wait for 10 seconds
    When I click the page title input
    And I wait for 1 seconds
    When I enter the title "My first page title"
    And I wait for 1 seconds
    When I click the page body editor
    And I wait for 1 seconds
    When I enter the body "My first page body"
    And I wait for 1 seconds
    When I click the publish button
    And I wait for 1 seconds
    When I click the continue button
    And I wait for 1 seconds
    When I click the confirm button
    And I wait for 3 seconds
    Then I see the success page creation message
```

##### create-page-steps.feature

```js
const { When, Then } = require('@cucumber/cucumber');
const { expect } = require('chai');

When('I click the page menu item', async function () {
  const element = await this.driver.$('*=Pages');
  return await element.click();
});

When('I click the new page button', async function () {
  const element = await this.driver.$('span*=New page');
  const parent = await element.$('..');
  return await parent.click();
});

When('I click the add feature image button from Unsplash', async function () {
  const element = await this.driver.$('.gh-editor-feature-image-unsplash');
  return await element.click();
});

When('I select the first image', async function () {
  const element = await this.driver.$('.gh-unsplash-button*=Insert image');
  return await element.click();
});

When('I click the page title input', async function () {
  const element = await this.driver.$('textarea.gh-editor-title');
  return await element.click();
});

When('I enter the title {kraken-string}', async function (title) {
  const element = await this.driver.$('textarea.gh-editor-title');
  return await element.setValue(title);
});

When('I click the page body editor', async function () {
  const element = await this.driver.$('.koenig-editor__editor-wrapper');
  return await element.click();
});

When('I enter the body {kraken-string}', async function (body) {
  const element = await this.driver.$('p[data-koenig-dnd-droppable=true]');
  return await element.setValue(body);
});

When('I click the publish button', async function () {
  const element = await this.driver.$('span*=Publish');
  const parent = await element.$('..');
  return await parent.click();
});

When('I click the continue button', async function () {
  const element = await this.driver.$('span*=Continue');
  const parent = await element.$('..');
  return await parent.click();
});

When('I click the confirm button', async function () {
  const element = await this.driver.$('span*=Publish page');
  const parent = await element.$('..');
  return await parent.click();
});

Then('I see the success page creation message', async function () {
  const element = await this.driver.$$('.gh-publish-title');
  expect(element).to.exist;
});
```

#### Playwright
```js
console.log('--------------------------------------------------------------------------------------------------------------');
console.log('Create Page - Scenario 1 - As an administrator user, I want to create a page');
console.log('--------------------------------------------------------------------------------------------------------------');
await page.type('input[id=identification]', adminUser);
await new Promise((r) => setTimeout(r, 1000));
await page.type('input[id=password]', password);
await new Promise((r) => setTimeout(r, 1000));
await page.screenshot({ path: './Create Page - Scenario 1/1 - Sign in.png' });
await page.click('.login.gh-btn.gh-btn-login');
await new Promise((r) => setTimeout(r, 3000));
await page.locator('text=Pages').click();
await new Promise((r) => setTimeout(r, 1000));
await page.locator('text=New page').click();
await new Promise((r) => setTimeout(r, 1000));
await page.screenshot({ path: './Create Page - Scenario 1/2 - Click new page.png' });
await page.fill('textarea.gh-editor-title.ember-text-area.gh-input.ember-view', 'My first page title');
await new Promise((r) => setTimeout(r, 1000));
await page.fill('div.koenig-editor__editor.__mobiledoc-editor.__has-no-content', 'My first page body');
await new Promise((r) => setTimeout(r, 1000));
await page.screenshot({ path: './Create Page - Scenario 1/3 - Fill page form.png' });
await page.locator('text=Publish').click();
await new Promise((r) => setTimeout(r, 1000));
await page.screenshot({ path: './Create Page - Scenario 1/4 - First confirmation.png' });
await page.locator('text=Continue, final review →').click();
await new Promise((r) => setTimeout(r, 1000));
await page.screenshot({ path: './Create Page - Scenario 1/5 - Second confirmation.png' });
await page.locator('text=Publish page, right now').click();
await new Promise((r) => setTimeout(r, 1000));
await page.screenshot({ path: './Create Page - Scenario 1/6 - Final confirmation.png' });
console.log('Create page - Scenario 1 - Completed');

console.log('--------------------------------------------------------------------------------------------------------------');
console.log('Create Page - Scenario 2 - As an administrator user I want to create a page with a feature image');
console.log('--------------------------------------------------------------------------------------------------------------');
await page.type('input[id=identification]', adminUser);
await new Promise((r) => setTimeout(r, 1000));
await page.type('input[id=password]', password);
await new Promise((r) => setTimeout(r, 1000));
await page.screenshot({ path: './Create Page - Scenario 2/1 - Sign in.png' });
await page.click('.login.gh-btn.gh-btn-login');
await new Promise((r) => setTimeout(r, 3000));
await page.locator('text=Pages').click();
await new Promise((r) => setTimeout(r, 1000));
await page.locator('text=New page').click();
await new Promise((r) => setTimeout(r, 1000));
await page.screenshot({ path: './Create Page - Scenario 2/2 - Click new page.png' });
await page.locator('.gh-editor-feature-image-unsplash').click();
await new Promise((r) => setTimeout(r, 5000));
await page.screenshot({ path: './Create Page - Scenario 2/3 - Pick unsplash image.png' });
await page.locator('text=Insert image').first().click();
await new Promise((r) => setTimeout(r, 5000));
await page.fill('textarea.gh-editor-title.ember-text-area.gh-input.ember-view', 'My first page title');
await new Promise((r) => setTimeout(r, 1000));
await page.fill('div.koenig-editor__editor.__mobiledoc-editor.__has-no-content', 'My first page body');
await new Promise((r) => setTimeout(r, 1000));
await page.screenshot({ path: './Create Page - Scenario 2/4 - Fill page form.png' });
await page.locator('text=Publish').click();
await new Promise((r) => setTimeout(r, 1000));
await page.screenshot({ path: './Create Page - Scenario 2/5 - First confirmation.png' });
await page.locator('text=Continue, final review →').click();
await new Promise((r) => setTimeout(r, 1000));
await page.screenshot({ path: './Create Page - Scenario 2/6 - Second confirmation.png' });
await page.locator('text=Publish page, right now').click();
await new Promise((r) => setTimeout(r, 1000));
await page.screenshot({ path: './Create Page - Scenario 2/7 - Final confirmation.png' });
console.log('Create page - Scenario 2 - Completed');
```