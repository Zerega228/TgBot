<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Магазин в Telegram</title>
    <script src="https://telegram.org/js/telegram-web-app.js"></script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            background: var(--tg-theme-bg-color, #ffffff);
            color: var(--tg-theme-text-color, #000000);
            padding: 10px;
            line-height: 1.4;
        }

        .container {
            max-width: 100%;
            margin: 0 auto;
        }

        .product {
            background: var(--tg-theme-secondary-bg-color, #f8f9fa);
            border-radius: 12px;
            padding: 15px;
            margin-bottom: 15px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        }

        .product img {
            width: 100%;
            border-radius: 8px;
            margin-bottom: 10px;
        }

        .product-title {
            font-size: 18px;
            font-weight: 600;
            margin-bottom: 5px;
        }

        .product-price {
            font-size: 20px;
            font-weight: 700;
            color: var(--tg-theme-button-color, #2481cc);
            margin-bottom: 10px;
        }

        .product-description {
            font-size: 14px;
            color: var(--tg-theme-hint-color, #999999);
            margin-bottom: 15px;
        }

        .add-to-cart {
            background: var(--tg-theme-button-color, #2481cc);
            color: var(--tg-theme-button-text-color, #ffffff);
            border: none;
            padding: 12px 20px;
            border-radius: 8px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            width: 100%;
            transition: opacity 0.2s;
        }

        .add-to-cart:active {
            opacity: 0.8;
        }

        .cart-section {
            position: fixed;
            bottom: 0;
            left: 0;
            right: 0;
            background: var(--tg-theme-bg-color, #ffffff);
            padding: 15px;
            border-top: 1px solid var(--tg-theme-hint-color, #eeeeee);
            box-shadow: 0 -2px 10px rgba(0,0,0,0.1);
        }

        .cart-info {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 10px;
        }

        .cart-total {
            font-size: 18px;
            font-weight: 600;
        }

        .checkout-btn {
            background: var(--tg-theme-button-color, #2481cc);
            color: var(--tg-theme-button-text-color, #ffffff);
            border: none;
            padding: 15px;
            border-radius: 8px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            width: 100%;
        }

        .checkout-btn:disabled {
            background: var(--tg-theme-hint-color, #cccccc);
            cursor: not-allowed;
        }

        .form-section {
            display: none;
            background: var(--tg-theme-secondary-bg-color, #f8f9fa);
            padding: 20px;
            border-radius: 12px;
            margin-bottom: 80px;
        }

        .form-group {
            margin-bottom: 15px;
        }

        .form-label {
            display: block;
            margin-bottom: 5px;
            font-weight: 500;
        }

        .form-input {
            width: 100%;
            padding: 12px;
            border: 1px solid var(--tg-theme-hint-color, #dddddd);
            border-radius: 8px;
            font-size: 16px;
            background: var(--tg-theme-bg-color, #ffffff);
            color: var(--tg-theme-text-color, #000000);
        }

        .form-select {
            width: 100%;
            padding: 12px;
            border: 1px solid var(--tg-theme-hint-color, #dddddd);
            border-radius: 8px;
            font-size: 16px;
            background: var(--tg-theme-bg-color, #ffffff);
            color: var(--tg-theme-text-color, #000000);
        }

        .back-btn {
            background: var(--tg-theme-secondary-bg-color, #f8f9fa);
            color: var(--tg-theme-text-color, #000000);
            border: 1px solid var(--tg-theme-hint-color, #dddddd);
            padding: 12px 20px;
            border-radius: 8px;
            font-size: 16px;
            cursor: pointer;
            width: 100%;
            margin-bottom: 10px;
        }

        .cart-items {
            max-height: 200px;
            overflow-y: auto;
            margin-bottom: 10px;
        }

        .cart-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 8px 0;
            border-bottom: 1px solid var(--tg-theme-hint-color, #eeeeee);
        }

        .cart-item:last-child {
            border-bottom: none;
        }

        .remove-item {
            color: #ff4444;
            background: none;
            border: none;
            font-size: 18px;
            cursor: pointer;
            padding: 5px;
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- Секция товаров -->
        <div id="products-section">
            <div class="product">
                <img src="https://via.placeholder.com/300x200/2481cc/ffffff?text=iPhone+15" alt="iPhone 15">
                <div class="product-title">iPhone 15 Pro</div>
                <div class="product-price">89 990 ₽</div>
                <div class="product-description">Новый iPhone 15 Pro с титановым корпусом и мощным процессором</div>
                <button class="add-to-cart" onclick="addToCart(1, 'iPhone 15 Pro', 89990)">Добавить в корзину</button>
            </div>

            <div class="product">
                <img src="https://via.placeholder.com/300x200/34c759/ffffff?text=AirPods+Pro" alt="AirPods Pro">
                <div class="product-title">AirPods Pro 2</div>
                <div class="product-price">24 990 ₽</div>
                <div class="product-description">Беспроводные наушники с шумоподавлением</div>
                <button class="add-to-cart" onclick="addToCart(2, 'AirPods Pro 2', 24990)">Добавить в корзину</button>
            </div>

            <div class="product">
                <img src="https://via.placeholder.com/300x200/ff9500/ffffff?text=MacBook+Air" alt="MacBook Air">
                <div class="product-title">MacBook Air M2</div>
                <div class="product-price">119 990 ₽</div>
                <div class="product-description">Легкий и мощный ноутбук для работы и творчества</div>
                <button class="add-to-cart" onclick="addToCart(3, 'MacBook Air M2', 119990)">Добавить в корзину</button>
            </div>
        </div>

        <!-- Секция формы заказа -->
        <div id="form-section" class="form-section">
            <button class="back-btn" onclick="showProducts()">← Назад к товарам</button>
            <h3>Оформление заказа</h3>
            
            <div class="form-group">
                <label class="form-label">Телефон *</label>
                <input type="tel" id="phone" class="form-input" placeholder="+7 (999) 123-45-67" required>
            </div>

            <div class="form-group">
                <label class="form-label">Адрес доставки *</label>
                <input type="text" id="address" class="form-input" placeholder="ул. Примерная, д. 1, кв. 1" required>
            </div>

            <div class="form-group">
                <label class="form-label">Станция метро (Москва) *</label>
                <select id="metro" class="form-select" required>
                    <option value="">Выберите станцию метро</option>
                    <option value="Китай-город">Китай-город</option>
                    <option value="Охотный ряд">Охотный ряд</option>
                    <option value="Лубянка">Лубянка</option>
                    <option value="Арбатская">Арбатская</option>
                    <option value="Библиотека им. Ленина">Библиотека им. Ленина</option>
                    <option value="Пушкинская">Пушкинская</option>
                    <option value="Тверская">Тверская</option>
                    <option value="Чеховская">Чеховская</option>
                    <option value="Театральная">Театральная</option>
                    <option value="Кузнецкий мост">Кузнецкий мост</option>
                </select>
            </div>

            <div class="form-group">
                <label class="form-label">Комментарий к заказу</label>
                <textarea id="comment" class="form-input" placeholder="Дополнительные пожелания..." rows="3"></textarea>
            </div>

            <button class="checkout-btn" onclick="submitOrder()">Подтвердить заказ</button>
        </div>

        <!-- Секция корзины -->
        <div class="cart-section">
            <div class="cart-info">
                <div class="cart-total">Итого: <span id="total-amount">0</span> ₽</div>
                <div id="item-count">0 товаров</div>
            </div>
            <div id="cart-items" class="cart-items"></div>
            <button id="checkout-btn" class="checkout-btn" onclick="showCheckoutForm()" disabled>
                Перейти к оформлению
            </button>
        </div>
    </div>

    <script>
        let cart = [];
        let tg = window.Telegram.WebApp;

        // Инициализация Telegram Web App
        tg.expand();
        tg.ready();

        // Функция добавления в корзину
        function addToCart(id, name, price) {
            const existingItem = cart.find(item => item.id === id);
            
            if (existingItem) {
                existingItem.quantity += 1;
            } else {
                cart.push({
                    id: id,
                    name: name,
                    price: price,
                    quantity: 1
                });
            }
            
            updateCart();
            tg.HapticFeedback.impactOccurred('light');
        }

        // Функция удаления из корзины
        function removeFromCart(id) {
            cart = cart.filter(item => item.id !== id);
            updateCart();
            tg.HapticFeedback.impactOccurred('medium');
        }

        // Обновление отображения корзины
        function updateCart() {
            const total = cart.reduce((sum, item) => sum + (item.price * item.quantity), 0);
            const itemCount = cart.reduce((sum, item) => sum + item.quantity, 0);
            
            document.getElementById('total-amount').textContent = total.toLocaleString();
            document.getElementById('item-count').textContent = `${itemCount} ${getNoun(itemCount, 'товар', 'товара', 'товаров')}`;
            
            const checkoutBtn = document.getElementById('checkout-btn');
            checkoutBtn.disabled = cart.length === 0;
            
            // Обновляем список товаров в корзине
            const cartItems = document.getElementById('cart-items');
            cartItems.innerHTML = '';
            
            cart.forEach(item => {
                const itemElement = document.createElement('div');
                itemElement.className = 'cart-item';
                itemElement.innerHTML = `
                    <span>${item.name} × ${item.quantity}</span>
                    <div>
                        <span>${(item.price * item.quantity).toLocaleString()} ₽</span>
                        <button class="remove-item" onclick="removeFromCart(${item.id})">×</button>
                    </div>
                `;
                cartItems.appendChild(itemElement);
            });
        }

        // Функция для правильного склонения слов
        function getNoun(number, one, two, five) {
            let n = Math.abs(number);
            n %= 100;
            if (n >= 5 && n <= 20) {
                return five;
            }
            n %= 10;
            if (n === 1) {
                return one;
            }
            if (n >= 2 && n <= 4) {
                return two;
            }
            return five;
        }

        // Показать форму оформления заказа
        function showCheckoutForm() {
            document.getElementById('products-section').style.display = 'none';
            document.getElementById('form-section').style.display = 'block';
            document.querySelector('.cart-section').style.display = 'none';
        }

        // Показать товары
        function showProducts() {
            document.getElementById('products-section').style.display = 'block';
            document.getElementById('form-section').style.display = 'none';
            document.querySelector('.cart-section').style.display = 'block';
        }

        // Отправка заказа
        function submitOrder() {
            const phone = document.getElementById('phone').value;
            const address = document.getElementById('address').value;
            const metro = document.getElementById('metro').value;
            const comment = document.getElementById('comment').value;

            // Простая валидация
            if (!phone || !address || !metro) {
                alert('Пожалуйста, заполните все обязательные поля');
                return;
            }

            // Формируем данные заказа
            const orderData = {
                products: cart,
                total: cart.reduce((sum, item) => sum + (item.price * item.quantity), 0),
                customer: {
                    phone: phone,
                    address: address,
                    metro: metro,
                    comment: comment
                },
                timestamp: new Date().toLocaleString('ru-RU')
            };

            // Отправляем данные в Telegram бота
            tg.sendData(JSON.stringify(orderData));
            
            // Показываем подтверждение
            tg.showAlert('Заказ успешно оформлен! С вами свяжутся в ближайшее время.');
            
            // Очищаем корзину и возвращаем к товарам
            cart = [];
            updateCart();
            showProducts();
            
            // Очищаем форму
            document.getElementById('phone').value = '';
            document.getElementById('address').value = '';
            document.getElementById('metro').value = '';
            document.getElementById('comment').value = '';
        }

        // Инициализация при загрузке
        updateCart();
    </script>
</body>
</html>
