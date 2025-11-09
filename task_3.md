## Баг-репорт 

**Заголовок:** Товары из каталога не добавляются в корзину

**Подробное описание:** На странице каталога https://www.saucedemo.com/inventory.html не добавляются в корзину 3 товара из 6 представленных. Кнопка “Add to cart” некликабельна для следующих товаров: 

- Sause Labs Bolt T-Shirt 

- Sause Labs Fleeece Jacket 

- Test.allTheThings() T-Shirt (Red)

**Ожидаемый результат:** Кнопка “Add to cart” кликабельна и товары добавляются в корзину

**Фактический результат:** товары не добавляются в корзину

**Шаги по воспроизведению:** 

1. Открыть сайт https://www.saucedemo.com/

2. Ввести валидный логин (error_user)

3. Ввести валидный пароль (secret_sauce)

4. Нажать на кнопку “Login”

5. На отображаемой странице https://www.saucedemo.com/inventory.html добавить товары в корзину: 

   - Sause Labs Bolt T-Shirt 

   - Sause Labs Fleeece Jacket 

   - Test.allTheThings() T-Shirt (Red) 

**Окружение:** Linux 6.8.0-48-generic, Google Chrome 127.0.6533.99 

**Важность:** Major 

**Срочность:** High 

**Дополнительная информация:** скриншот, демонстрирующий проблему, приложен

![Скриншот](img/scr.png)