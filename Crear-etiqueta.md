## Crear Etiqueta

### Descripción

Permite la creación de etiquetas

### Escenarios de prueba

1. Crear una etiqueta con un nombre valido
2. Crear una etiqueta especificando slug y descripción
3. Crear una etiqueta con el nombre y una tarjeta de facebook
4. Iniciar la creación de etiqueta y volver a la lista de tags sin guardar los cambios

### Herramientas

#### Kraken

##### properties.json

```json
{
  "LOGIN_URL": "http://localhost:2368/ghost/#/signin",
  "USERNAME": "user@test.com",
  "PASSWORD": "Pass12345"
}
```

##### crear_tag.feature

```feature
Feature: Crear tag

@user1 @web
Scenario: Como usario administrador, quiero crear un tag solo con el nombre
    Given I navigate to page "http://localhost:2368/ghost/"
    And I wait for 3 seconds
    When I enter email "<USERNAME>"
    And I wait for 1 seconds
    And I enter password "<PASSWORD>"
    And I wait for 1 seconds
    And I click next
    And I wait for 3 seconds
    And I click on Tags section
    And I wait for 1 seconds
    And I click on New Tag button
    And I wait for 1 seconds
    And I set the tag name as "Nuevo tag1"
    And I wait for 1 seconds
    And I click on the save button
    And I wait for 1 seconds
    Then I expect to find the saved button

@user2 @web
Scenario: Como usario administrador, quiero crear un tag especificando slug y descripción
    Given I navigate to page "http://localhost:2368/ghost/"
    And I wait for 3 seconds
    When I enter email "<USERNAME>"
    And I wait for 1 seconds
    And I enter password "<PASSWORD>"
    And I wait for 1 seconds
    And I click next
    And I wait for 3 seconds
    And I click on Tags section
    And I wait for 1 seconds
    And I click on New Tag button
    And I wait for 1 seconds
    And I set the tag name as "Nuevo tag1"
    And I wait for 1 seconds
    And I set the slug name as "slugSample"
    And I wait for 1 seconds
    And I set the description as "This is the description"
    And I wait for 1 seconds
    And I click on the save button
    And I wait for 1 seconds
    Then I expect to find the saved button

@user3 @web
Scenario: Como usario administrador, quiero crear un tag con el nombre y una tarjeta de facebook
    Given I navigate to page "http://localhost:2368/ghost/"
    And I wait for 3 seconds
    When I enter email "<USERNAME>"
    And I wait for 1 seconds
    And I enter password "<PASSWORD>"
    And I wait for 1 seconds
    And I click next
    And I wait for 3 seconds
    And I click on Tags section
    And I wait for 1 seconds
    And I click on New Tag button
    And I wait for 1 seconds
    And I set the tag name as "Nuevo tag"
    And I wait for 1 seconds
    And I select the facebook card section
    And I wait for 1 seconds
    And I set the title "Mi titulo de tarjeta" in the facebook card
    And I wait for 1 seconds
    Then I expect to see the facebook card preview with title "Mi titulo de tarjeta"
    And I click on the save button
    And I wait for 1 seconds
    Then I expect to find the saved button

@user4 @web
Scenario: Como usario administrador, quiero volver a la lista de tags sin guardar los cambios
    Given I navigate to page "http://localhost:2368/ghost/"
    And I wait for 3 seconds
    When I enter email "<USERNAME>"
    And I wait for 1 seconds
    And I enter password "<PASSWORD>"
    And I wait for 1 seconds
    And I click next
    And I wait for 3 seconds
    And I click on Tags section
    And I wait for 1 seconds
    And I click on New Tag button
    And I wait for 1 seconds
    And I set the tag name as "Nuevo tag"
    And I wait for 1 seconds
    And I click on Tags section
    And I wait for 1 seconds
    And I click on the leave button
    Then I expect to find the title Tags of the previous section
```

##### step.js

```js
const { When, Then } = require('@cucumber/cucumber');
const expect = require('chai').expect;

When('I click next', async function(){
    let element = await this.driver.$('.login');
    return await element.click();
})

When('I click on new post', async function(){
    let element = await this.driver.$('a[href="#/editor/post/"]');
    return await element.click();
})

When('I set the {string} title', async function(title){
    let element = await this.driver.$('textarea[placeholder="Post title"]');
    return await element.setValue(title);
});

When('I click into the post body', async function(){
    let element = await this.driver.$('p[data-koenig-dnd-droppable=true]');
    return await element.click();
})

When('I set the {string} body', async function(body){
    let element = await this.driver.$('p[data-koenig-dnd-droppable=true]');
    return await element.setValue(body);
})

When('I publish the post', async function(){
    let element = await this.driver.$('.gh-publish-trigger');
    return await element.click();
})

When ('I confirm the publishing post', async function(){
    let element = await this.driver.$('.gh-publish-cta');
    return await element.click();
})

When ('I double confirm the publishing post', async function(){
    let element = await this.driver.$('.gh-publish-cta > button');
    return await element.click();
})

When('I move to the body field', async function(){
    await this.driver.$('p[data-koenig-dnd-droppable=true]').moveTo();
})

When('I click on the add card button', async function(){
    let element = await this.driver.$('.koenig-plus-menu-button');
    return await element.click();
})

When('I select the bookmark option', async function(){
    let element = await this.driver.$('div[title="Bookmark"]')
    return await element.click();
})

When('I write the url {string}', async function(url){
    let element = await this.driver.$('input[name="url"]');
    return await element.setValue(url);
})

When('I click on the preview button', async function(){
    let element = await this.driver.$('.gh-editor-preview-trigger');
    return await element.click();
})

When('I click on the post settings button', async function(){
    let element = await this.driver.$('button[title="Settings"]')
    return await element.click();
})

When('I click on the facebook card', async function(){
    let element = await this.driver.$$('.nav-list-item')[2];
    return await element.click();
});

When('I fill the title with {string} and the description with {string}', async function(title, description){
    let elementTitle = await this.driver.$('input[name="post-setting-og-title"]');
    await elementTitle.setValue(title);

    let elementDescription = await this.driver.$('textarea[name="post-setting-og-description"]');
    return await elementDescription.setValue(description);
})

When ('I click on Tags section', async function(){
    let element = await this.driver.$('a[href="#/tags/"]');
    return await element.click();
});

When('I click on New Tag button', async function(){
    let element = await this.driver.$('a[href="#/tags/new/"]')
    return await element.click();
})

When ('I set the tag name as {string}', async function(tagName){
    let element = await this.driver.$('input[name="name"]');
    return await element.setValue(tagName);
})

When('I click on the save button', async function(){
    let element = await this.driver.$('.mb15 > .gh-canvas-header > header > section > button');
    return await element.click();
})

When('I set the slug name as {string}', async function(tagSlug){
    let element = await this.driver.$('input[name="slug"]');
    await element.clearValue();
    return await element.setValue(tagSlug);
})

When('I set the description as {string}', async function(tagDescription){
    let element = await this.driver.$('textarea[name="description"]');
    return await element.setValue(tagDescription);
})

When('I select the facebook card section', async function(){
    let element = await this.driver.$$('.gh-btn-expand')[2];
    return await element.click();
});

When('I set the title {string} in the facebook card', async function(title){
    let element = await this.driver.$('input[name="ogTitle"]');
    return await element.setValue(title);
})

When('I click on the leave button', async function(){
    let element = await this.driver.$('.gh-btn-red');
    return await element.click();
})

/**
 * "Then" steps
 */

Then('I see the post confirmation', async function(){
    let element = await this.driver.$$('.gh-publish-title');
    expect(element.length > 0).to.equal(true);
})

Then('I see the preview of the bookmark', async function(){
    let element = await this.driver.$$('.koenig-card-click-overlay');
    let elementWaiting = await this.driver.$$('.__mobiledoc-card');
    expect(element.length > 0 || elementWaiting.length > 0).to.equal(true);
})

Then('I see the preview of the post', async function(){
    let element = await this.driver.$$('.gh-post-preview-container');
    expect(element.length > 0).to.equal(true);
})

Then('I see the preview of the facebook card with the title {string} and the description {string}', async function(title, description){
    let elementTitleList = await this.driver.$$('.gh-social-og-preview-title');
    expect(elementTitleList.length > 0).to.equal(true);
    let elementTitle = await elementTitleList[0].getText();
    expect(elementTitle).to.include(title);

    let elementDescriptionList = await this.driver.$$('.gh-social-og-preview-desc');
    expect(elementDescriptionList.length > 0).to.equal(true);
    let elementDescription = await elementDescriptionList[0].getText();
    expect(elementDescription).to.include(description);
})

Then('I expect to find the saved button', async function(){
    let element = await this.driver.$('.mb15 > .gh-canvas-header > header > section > button');
    expect(await element.getText()).to.include("Saved");
})

Then('I expect to see the facebook card preview with title {string}', async function(title){
    let elements = await this.driver.$$('.gh-og-container');
    expect(elements.length > 0).to.equal(true);

    let elementTitle = await this.driver.$('.gh-social-og-preview-title');
    expect(await elementTitle.getText()).to.contain(title);
})

Then('I expect to find the title Tags of the previous section', async function(){
    let elements = await this.driver.$$('.gh-canvas-title');
    expect(elements.length > 0).to.equal(true);

    let text = await elements[0].getText();
    expect(text).to.include("Tags");
})
```

#### Playwright
```js   
    console.log('--------------------------------------------------------------------------------------------------------------')
    console.log('Crear Tag - Escenario 1 - As an admin user I want to create a tag with just the name')
    console.log('--------------------------------------------------------------------------------------------------------------')
    await page.fill('input.email.ember-text-field.gh-input.ember-view', adminUser);
    await new Promise(r => setTimeout(r, 1000));
    await page.fill('input.password.ember-text-field.gh-input.ember-view', password);
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Crear Tag - escenario1/1 - Ingreso de credenciales.png'})
    await page.click('button.login.gh-btn.gh-btn-login.gh-btn-block.gh-btn-icon.js-login-button.ember-view');
    await new Promise(r => setTimeout(r, 3000));
    await page.locator('text=Tags').click();
    await new Promise(r => setTimeout(r, 1000));
    await page.locator('text=New tag').click();
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Crear Tag - escenario1/2 - Clic en nuevo tag.png'})
    await page.type('input[id=tag-name]', 'Nuevo tag1');
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Crear Tag - escenario1/3 - Ingreso del nombre del tag.png'})
    await page.locator('text=Save').click();
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Crear Tag - escenario1/4 - Se guarda el Tag y el botón se muestra como Saved.png'})
    console.log('Crear Tag - Finaliza escenario 1')    

    console.log('--------------------------------------------------------------------------------------------------------------')
    console.log('Crear Tag - Escenario 2 - As an admin user I want to create a tag with the name, a specific slug and a description')
    console.log('--------------------------------------------------------------------------------------------------------------')
    await page.fill('input.email.ember-text-field.gh-input.ember-view', adminUser);
    await new Promise(r => setTimeout(r, 1000));
    await page.fill('input.password.ember-text-field.gh-input.ember-view', password);
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Crear Tag - escenario2/1 - Ingreso de credenciales.png'})
    await page.click('button.login.gh-btn.gh-btn-login.gh-btn-block.gh-btn-icon.js-login-button.ember-view');
    await new Promise(r => setTimeout(r, 3000));
    await page.locator('text=Tags').click();
    await new Promise(r => setTimeout(r, 1000));
    await page.locator('text=New tag').click();
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Crear Tag - escenario2/2 - Clic en nuevo tag.png'})
    await page.type('input[id=tag-name]', 'Nuevo tag2');
    await new Promise(r => setTimeout(r, 1000));
    await page.fill('id=tag-slug', '');
    await new Promise(r => setTimeout(r, 1000));
    await page.type('input[id=tag-slug]', 'slugSample');
    await new Promise(r => setTimeout(r, 1000));
    await page.type('textarea[id=tag-description]', 'This is the description');
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Crear Tag - escenario2/3 - Ingreso del nombre, slug y descripción.png'})
    await page.locator('text=Save').click();
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Crear Tag - escenario2/4 - Se guarda el Tag y el botón se muestra como Saved.png'})
    console.log('Crear Tag - Finaliza escenario 2')  

    console.log('--------------------------------------------------------------------------------------------------------------')
    console.log('Crear Tag - Escenario 3 - As an admin user I want to create a tag with just the name and a facebook card')
    console.log('--------------------------------------------------------------------------------------------------------------')
    await page.fill('input.email.ember-text-field.gh-input.ember-view', adminUser);
    await new Promise(r => setTimeout(r, 1000));
    await page.fill('input.password.ember-text-field.gh-input.ember-view', password);
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Crear Tag - escenario3/1 - Ingreso de credenciales.png'})
    await page.click('button.login.gh-btn.gh-btn-login.gh-btn-block.gh-btn-icon.js-login-button.ember-view');
    await new Promise(r => setTimeout(r, 3000));
    await page.locator('text=Tags').click();
    await new Promise(r => setTimeout(r, 1000));
    await page.locator('text=New tag').click();
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Crear Tag - escenario3/2 - Clic en nuevo tag.png'})
    await page.type('input[id=tag-name]', 'Nuevo tag3');
    await new Promise(r => setTimeout(r, 1000));
    await page.locator(':nth-match(:text("Expand"), 3)').click();
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Crear Tag - escenario3/3 - Clic en expand Facebook card.png'})
    await page.type('input[id=og-title]', 'Mi titulo de tarjeta');
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Crear Tag - escenario3/4 - Se agrega el titulo de la tarjeta.png'})
    await page.locator('text=Save').click();
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Crear Tag - escenario3/5 - Se guarda el tag con una tarjeta de Facebook.png'})
    console.log('Crear Tag - Finaliza escenario 3')

    console.log('--------------------------------------------------------------------------------------------------------------')
    console.log('Crear Tag - Escenario 4 - As an admin user I want to get back to the list of tags without saving the changes of the new tag')
    console.log('--------------------------------------------------------------------------------------------------------------')
    await page.fill('input.email.ember-text-field.gh-input.ember-view', adminUser);
    await new Promise(r => setTimeout(r, 1000));
    await page.fill('input.password.ember-text-field.gh-input.ember-view', password);
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Crear Tag - escenario4/1 - Ingreso de credenciales.png'})
    await page.click('button.login.gh-btn.gh-btn-login.gh-btn-block.gh-btn-icon.js-login-button.ember-view');
    await new Promise(r => setTimeout(r, 3000));
    await page.locator('text=Tags').click();
    await new Promise(r => setTimeout(r, 1000));
    await page.locator('text=New tag').click();
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Crear Tag - escenario4/2 - Clic en nuevo tag.png'})
    await page.type('input[id=tag-name]', 'Nuevo tag4');
    await new Promise(r => setTimeout(r, 1000));
    await page.goBack();
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Crear Tag - escenario4/3 - Confirmación de retornar sin guardar cambios.png'})
    await page.locator(':nth-match(:text("Leave"), 2)').click();
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Crear Tag - escenario4/4 - Se retorna a la lista de Tags sin el nuevo tag guardado.png'})
    console.log('Crear Tag - Finaliza escenario 4')
```