### Descripción

Permite la creación de publicaciones

### Escenarios de prueba

1. Crear una publicación
2. Crear una publicación con un marcador
3. Visualizar la vista previa de la publicación
4. Crear una publicación con una tarjeta de facebook

### Herramientas

#### Kraken

##### properties.json

```json
{
  "LOGIN_URL": "http://localhost:2368/ghost/#/signin",
  "USERNAME": "user@test.com",
  "PASSWORD": "Pass12345*"
}
```

##### crear_post.feature

```feature
Feature: Crear post

@user1 @web
Scenario: Como usario administrador, quiero crear un post
    Given I navigate to page "http://localhost:2368/ghost/"
    And I wait for 3 seconds
    When I enter email "<USERNAME>"
    And I wait for 1 seconds
    And I enter password "<PASSWORD>"
    And I wait for 1 seconds
    And I click next
    And I wait for 3 seconds
    And I click on new post
    And I wait for 1 seconds
    And I set the "Titulo post" title
    And I wait for 1 seconds
    And I click into the post body
    And I wait for 1 seconds
    And I set the "Cuerpo post" body
    And I wait for 1 seconds
    And I publish the post
    And I wait for 1 seconds
    And I confirm the publishing post
    And I wait for 1 seconds
    And I double confirm the publishing post
    And I wait for 2 seconds
    Then I see the post confirmation

@user2 @web
Scenario: Como administrador, quiero crear un post con un bookmark
    Given I navigate to page "http://localhost:2368/ghost/"
    And I wait for 3 seconds
    When I enter email "<USERNAME>"
    And I wait for 1 seconds
    And I enter password "<PASSWORD>"
    And I wait for 1 seconds
    And I click next
    And I wait for 3 seconds
    And I click on new post
    And I wait for 1 seconds
    And I move to the body field
    And I wait for 1 seconds
    And I click on the add card button
    And I wait for 1 seconds
    And I select the bookmark option
    And I wait for 1 seconds
    And I write the url "https://www.uniandes.edu.co"
    And I wait for 1 seconds
    And I click into the post body
    And I wait for 1 seconds
    And I set the "Titulo post con bookmark" title
    And I wait for 5 seconds
    Then I see the preview of the bookmark
    And I wait for 1 seconds
    And I publish the post
    And I wait for 1 seconds
    And I confirm the publishing post
    And I wait for 1 seconds
    And I double confirm the publishing post
    And I wait for 2 seconds
    Then I see the post confirmation

@user3 @web
Scenario: Como usario administrador, quiero visualizar la vista previa de mi post
    Given I navigate to page "http://localhost:2368/ghost/"
    And I wait for 3 seconds
    When I enter email "<USERNAME>"
    And I wait for 1 seconds
    And I enter password "<PASSWORD>"
    And I wait for 1 seconds
    And I click next
    And I wait for 3 seconds
    And I click on new post
    And I wait for 1 seconds
    And I set the "Titulo post preview" title
    And I wait for 1 seconds
    And I click into the post body
    And I wait for 1 seconds
    And I set the "Cuerpo post preview" body
    And I wait for 1 seconds
    And I click on the preview button
    And I wait for 1 seconds
    Then I see the preview of the post

@user4 @web
Scenario: Como usario administrador, quiero crear un post con una tarjeta de facebook
    Given I navigate to page "http://localhost:2368/ghost/"
    And I wait for 3 seconds
    When I enter email "<USERNAME>"
    And I wait for 1 seconds
    And I enter password "<PASSWORD>"
    And I wait for 1 seconds
    And I click next
    And I wait for 3 seconds
    And I click on new post
    And I wait for 1 seconds
    And I set the "Titulo post facebook card" title
    And I wait for 1 seconds
    And I click into the post body
    And I wait for 1 seconds
    And I set the "Cuerpo post facebook card" body
    And I wait for 1 seconds
    And I click on the post settings button
    And I wait for 1 seconds
    And I click on the facebook card
    And I wait for 1 seconds
    And I fill the title with "Título post en facebook" and the description with "Descripcion post en facebook"
    And I wait for 1 seconds
    Then I see the preview of the facebook card with the title "Título post en facebook" and the description "Descripcion post en facebook"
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
    console.log('Crear Post - Escenario 1 - Como usario administrador, quiero crear un post')
    console.log('--------------------------------------------------------------------------------------------------------------')
    await page.fill('input.email.ember-text-field.gh-input.ember-view', adminUser);
    await new Promise(r => setTimeout(r, 1000));
    await page.fill('input.password.ember-text-field.gh-input.ember-view', password);
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Crear Post - escenario1/1 - Ingreso de credenciales.png'})
    await page.click('button.login.gh-btn.gh-btn-login.gh-btn-block.gh-btn-icon.js-login-button.ember-view');
    await new Promise(r => setTimeout(r, 3000));
    await page.locator('a.ember-view.gh-secondary-action.gh-nav-new-post').click();
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Crear Post - escenario1/2 - Clic en nuevo Post.png'})
    await page.fill('textarea.gh-editor-title.ember-text-area.gh-input.ember-view', 'Titulo post');
    await new Promise(r => setTimeout(r, 1000));
    await page.fill('div.koenig-editor__editor.__mobiledoc-editor.__has-no-content', 'Cuerpo post');
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Crear Post - escenario1/3 - Ingreso datos del nuevo Post.png'})
    await page.locator('button', { hasText: 'Publish' }).click();
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Crear Post - escenario1/4 - Primera confirmación.png'})
    await page.locator('text=Continue, final review →').click();
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Crear Post - escenario1/5 - Segunda confirmación.png'})
    await page.locator('text=Publish post, right now').click();
    await new Promise(r => setTimeout(r, 2000));
    await page.screenshot({path: './Crear Post - escenario1/6 - Confirmación final del Post.png'})
    console.log('Crear Post - Finaliza escenario 1')    

    console.log('--------------------------------------------------------------------------------------------------------------')
    console.log('Crear Post - Escenario 2 - Como administrador, quiero crear un post con un bookmark')
    console.log('--------------------------------------------------------------------------------------------------------------')
    await page.fill('input.email.ember-text-field.gh-input.ember-view', adminUser);
    await new Promise(r => setTimeout(r, 1000));
    await page.fill('input.password.ember-text-field.gh-input.ember-view', password);
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Crear Post - escenario2/1 - Ingreso de credenciales.png'})
    await page.click('button.login.gh-btn.gh-btn-login.gh-btn-block.gh-btn-icon.js-login-button.ember-view');
    await new Promise(r => setTimeout(r, 3000));
    await page.locator('a.ember-view.gh-secondary-action.gh-nav-new-post').click();
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Crear Post - escenario2/2 - Clic en nuevo Post.png'})
    await page.locator('div.koenig-editor__editor.__mobiledoc-editor.__has-no-content').click();
    await new Promise(r => setTimeout(r, 1000));
    await page.locator('button.koenig-plus-menu-button.flex.justify-center.items-center.relative.w7.h7.w9-ns.h9-ns.ba.b--midlightgrey-l2.bg-white.br-100.anim-normal').click();
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Crear Post - escenario2/3 - Se abre el menú de tarjetas.png'})
    await page.locator('div.f8.lh-heading.darkgrey.tracked-1.fw4.ma0.ml4.flex-grow-1.truncate', { hasText: 'Bookmark' }).click();  
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Crear Post - escenario2/4 - Se abre el form del bookmark.png'})
    await page.fill('input.miw-100.pa2.ba.br2.b--lightgrey-d2.f7.form-text.lh-title.tracked-2.h10.nl2.nr2','https://www.uniandes.edu.co');
    await new Promise(r => setTimeout(r, 1000));
    await page.fill('textarea.gh-editor-title.ember-text-area.gh-input.ember-view', 'Titulo post con bookmark');
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Crear Post - escenario2/5 - Ingreso datos del nuevo Post.png'})
    await page.locator('span', { hasText: 'Publish' }).click();
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Crear Post - escenario2/6 - Primera confirmación.png'})
    await page.locator('text=Continue, final review →').click();
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Crear Post - escenario2/7 - Segunda confirmación.png'})
    await page.locator('text=Publish post, right now').click();
    await new Promise(r => setTimeout(r, 2000));
    await page.screenshot({path: './Crear Post - escenario2/8 - Confirmación final del Post.png'})
    console.log('Crear Post - Finaliza escenario 2')  

    console.log('--------------------------------------------------------------------------------------------------------------')
    console.log('Crear Post - Escenario 3 - Como usario administrador, quiero visualizar la vista previa de mi post')
    console.log('--------------------------------------------------------------------------------------------------------------')
    await page.fill('input.email.ember-text-field.gh-input.ember-view', adminUser);
    await new Promise(r => setTimeout(r, 1000));
    await page.fill('input.password.ember-text-field.gh-input.ember-view', password);
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Crear Post - escenario3/1 - Ingreso de credenciales.png'})
    await page.click('button.login.gh-btn.gh-btn-login.gh-btn-block.gh-btn-icon.js-login-button.ember-view');
    await new Promise(r => setTimeout(r, 3000));
    await page.locator('a.ember-view.gh-secondary-action.gh-nav-new-post').click();
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Crear Post - escenario3/2 - Clic en nuevo Post.png'})
    await page.fill('textarea.gh-editor-title.ember-text-area.gh-input.ember-view', 'Titulo post preview');
    await new Promise(r => setTimeout(r, 1000));
    await page.fill('div.koenig-editor__editor.__mobiledoc-editor.__has-no-content', 'Cuerpo post preview"');
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Crear Post - escenario3/3 - Ingreso datos del nuevo Post.png'})
    await page.locator('button', { hasText: 'Preview' }).click();
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Crear Post - escenario3/4 - Se observa el preview del Post.png'})
    console.log('Crear Post - Finaliza escenario 3')    

    console.log('--------------------------------------------------------------------------------------------------------------')
    console.log('Crear Post - Escenario 4 - Como usario administrador, quiero crear un post con una tarjeta de facebook')
    console.log('--------------------------------------------------------------------------------------------------------------')
    await page.fill('input.email.ember-text-field.gh-input.ember-view', adminUser);
    await new Promise(r => setTimeout(r, 1000));
    await page.fill('input.password.ember-text-field.gh-input.ember-view', password);
    await new Promise(r => setTimeout(r, 1000));
    await page.screenshot({path: './Crear Post - escenario4/1 - Ingreso de credenciales.png'})
    await page.click('button.login.gh-btn.gh-btn-login.gh-btn-block.gh-btn-icon.js-login-button.ember-view');
    await new Promise(r => setTimeout(r, 3000));
    console.log('Project loaded');
```