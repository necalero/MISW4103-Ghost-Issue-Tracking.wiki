# Descripción de las Estrategias Usadas y su Integración en los Escenarios de Pruebas

Para las pruebas de Ghost, hemos implementado tres estrategias distintas de generación de datos: mediante pool de datos a priori, genración pseudo aleatoria dinámica, y aleatoria. A continuación, se detallan estas estrategias y su integración en los escenarios de pruebas.

## Pool de Datos A Priori
Para los escenarios que requerían datos predefinidos, se generó una pool de datos de antemano. En algunas pruebas, los datos se quemaron directamente en los archivos de prueba, mientras que en otros casos se definieron en un archivo .csv, completado con Mockaroo. El dataset se puede encontrar en el siguiente enlace: [Mockaroo Dataset](https://api.mockaroo.com/api/4eed22d0?count=100&key=343b9010).

Para manejar los datos del .csv en Cypress, se instaló la librería "paparse" para convertir la información del .csv a un formato utilizable por Cypress. Para ello, se creó un comando llamado `readCsv` que traduce el .csv y permite leer los datos en Cypress:

```
  Cypress.Commands.add('readCsv', (filePath) => {
    return cy.readFile(filePath).then((csvString) => {
      return new Cypress.Promise((resolve) => {
        Papa.parse(csvString, {
          header: true,
          complete: (results) => {
            resolve(results.data);
          }
        });
      });
    });
  });
```
Para leer los datos del .csv, primero utilizamos el comando creado para leer el archivo. Luego, verificamos que los datos se hayan cargado correctamente asegurándonos de que la fila 1 contiene la propiedad `contenido_valido`. Una vez confirmada la existencia de la propiedad, continuamos con la prueba y accedemos al valor del campo correspondiente.
```
cy.readCsv('./cypress/dataset.csv').then((registro) => {
  expect(registro[fila]).to.have.property('contenido_valido').that.is.a('string');
  
    cy.get('[class*="gh-editor-title ember-text-area gh-input ember-view"]')
      .type(registro[1].titulo_valido);
    cy.get('[class*="koenig-editor w-100 flex-grow relative center mb0 mt0 ember-view"]')
        .type(registro[1].contenido_valido);

    cy.contains('Publish').click();
    cy.wait(5000);
    cy.contains('Continue, final review').click();
    cy.wait(2000);
    cy.contains('Publish page, right now').click();
    
});
```
## Generación Pseudo Aleatoria Dinámica
Para los escenarios que requerían que los datos tuvieran cierto formato o longitud especifica, o alguna condición que impidiera que se generará de forma totalmente aleatoria, se utilizaron funciones generadoras. 

### Generación Dinámica de Colores
Un ejemplo de esto es para la creación de etiquetas en la aplicación, en donde los colores de estas deben seguir el formato hexadecimal. Esta función genera valores validos para el campo, lo que ayuda a descubrir posibles problemas con entradas inesperadas.

La función es la siguiente (Archivo step.js del proyecto Kraken Ghost):
```
function generateRandomColor() {
    return '' + Math.floor(Math.random()*16777215).toString(16).padStart(6, '0');
}

...

When('I enter a pseudo-random tag color', async function(){
    let element = await this.driver.$('div > main > section > form > div:nth-child(2) > section > div > div:nth-child(1) > div:nth-child(1) > div:nth-child(2) > div > input');
    let randomColor = generateRandomColor();
    return await element.setValue(randomColor);
});
```

### Generación de cadenas de caracteres con longitud especifica:
Otro ejemplo de generación pseudo aleatoria es la generación de cadenas de caracteres con longitud especifica. Esto es util para verificar el correcto funcionamiento de las entradas con valores limite. Es decir, si la longitud maxima definida para un campo es de n caracteres, se efectuaron escenarios de prueba con n-1 caracteres, n caracteres y n+1 caracteres. 

La función es la siguiente (Archivo step.js del proyecto Kraken Ghost):
```
function generateStringByLength(n) {
    const chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789';
    let result = '';
    for (let i = 0; i < n; i++) {
        result += chars.charAt(Math.floor(Math.random() * chars.length));
    }
    return result;
}

...

When('I enter a 499 character description', async function(){
    let element = await this.driver.$('#tag-description');
    let validDescription = generateStringByLength(499);
    return await element.setValue(validDescription);
});

When('I enter a 500 character description', async function(){
    let element = await this.driver.$('#tag-description');
    let validDescription = generateStringByLength(500);
    return await element.setValue(validDescription);
});

When('I enter a 501 character description', async function(){
    let element = await this.driver.$('#tag-description');
    let validDescription = generateStringByLength(501);
    return await element.setValue(validDescription);
});
```

## Generación Aleatoria
La generación aleatoria de datos se utilizó en una gran cantidad de los escenarios de pruebas planteados, debido a que por su natulareza aleatoria, estos permitian probar de manera efectiva el manejo que daban los distintos campos de la aplicación a entradas no convencionales.

En Kraken, la generación aleatoria se maneja utilizando la libreria faker-js, que viene incluida por defecto. Un ejemplo de este uso es el escenario _createMemberValidNameEmptyEmail_:
```
And I enter the new member name "$name"
```
Este generará un nombre aleatorio cada vez que se ejecuta la prueba.

## Generacion de datos usando faker 

Faker es una biblioteca que permite generar datos de prueba aleatorios y realistas para una gran variedad de casos de uso. Es una herramienta muy popular entre los desarrolladores de software, ya que les permite ahorrar tiempo y esfuerzo al crear datos ficticios para sus aplicaciones.

Tipos de datos que se pueden generar con Faker:

Información personal: Nombres, apellidos, direcciones de correo electrónico, números de teléfono, direcciones físicas, fechas de nacimiento, etc.
Datos financieros: Números de tarjetas de crédito, números de cuentas bancarias, códigos CVV, etc.
Contenido de texto: Párrafos, frases, palabras, nombres de usuario, contraseñas, etc.
Imágenes: Avatares, fotos de paisajes, fotos de productos, etc.
Datos locales: Nombres de calles, ciudades, países, códigos postales, etc.
Datos de comercio electrónico: Productos, precios, categorías, descuentos, etc.
Datos del sistema: Fechas y horas, direcciones IP, UUID, etc. 
---
## Conclusión

Las estrategias de generación de datos utilizadas en las pruebas de Ghost añaden completitud y robustez a estas, cubriendo una amplia gama de posibles escenarios. Al combinar un pool de datos estático, generación de datos pseudoaleatoria y escenarios con generación aleatoria, podemos descubrir y resolver una variedad de problemas potenciales que podrían no ser evidentes en pruebas menos variadas.
