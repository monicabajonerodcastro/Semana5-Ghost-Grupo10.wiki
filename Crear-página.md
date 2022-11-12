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

#### Playwright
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

#### Playwright
```JS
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