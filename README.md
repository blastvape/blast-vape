# blast-vape
Магазин для онлайн заказов в blast vape 
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BLAST VAPE - Оформление заказа</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Arial', sans-serif;
        }

        body {
            background: #000000;
            color: white;
            min-height: 100vh;
            padding: 20px;
            background: linear-gradient(135deg, #000000 0%, #1a0000 100%);
        }

        .container {
            max-width: 600px;
            margin: 0 auto;
            background: rgba(26, 0, 0, 0.8);
            padding: 30px;
            border-radius: 15px;
            border: 2px solid #800020;
            box-shadow: 0 0 30px rgba(128, 0, 32, 0.3);
        }

        .logo {
            text-align: center;
            margin-bottom: 30px;
        }

        .logo h1 {
            font-size: 3.5em;
            font-weight: bold;
            background: linear-gradient(45deg, #800020, #ff0000, #800020);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            text-shadow: 0 0 20px rgba(128, 0, 32, 0.5);
            animation: glow 2s ease-in-out infinite alternate;
        }

        @keyframes glow {
            from {
                text-shadow: 0 0 10px rgba(128, 0, 32, 0.5);
            }
            to {
                text-shadow: 0 0 20px rgba(255, 0, 0, 0.8), 0 0 30px rgba(128, 0, 32, 0.6);
            }
        }

        .form-group {
            margin-bottom: 25px;
        }

        label {
            display: block;
            margin-bottom: 8px;
            font-weight: bold;
            color: #ff6666;
            text-transform: uppercase;
            font-size: 14px;
            letter-spacing: 1px;
        }

        input, textarea {
            width: 100%;
            padding: 15px;
            background: rgba(0, 0, 0, 0.7);
            border: 2px solid #800020;
            border-radius: 8px;
            color: white;
            font-size: 16px;
            transition: all 0.3s ease;
        }

        input:focus, textarea:focus {
            outline: none;
            border-color: #ff0000;
            background: rgba(128, 0, 32, 0.1);
            box-shadow: 0 0 10px rgba(255, 0, 0, 0.3);
        }

        input::placeholder, textarea::placeholder {
            color: #666;
        }

        textarea {
            height: 120px;
            resize: vertical;
        }

        .required::after {
            content: " *";
            color: #ff0000;
        }

        .btn {
            width: 100%;
            padding: 18px;
            background: linear-gradient(135deg, #800020, #ff0000);
            color: white;
            border: none;
            border-radius: 8px;
            font-size: 18px;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            text-transform: uppercase;
            letter-spacing: 2px;
            position: relative;
            overflow: hidden;
        }

        .btn:hover {
            background: linear-gradient(135deg, #ff0000, #800020);
            transform: translateY(-2px);
            box-shadow: 0 5px 20px rgba(255, 0, 0, 0.4);
        }

        .btn:active {
            transform: translateY(0);
        }

        .btn::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);
            transition: 0.5s;
        }

        .btn:hover::before {
            left: 100%;
        }

        .success-message {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            background: linear-gradient(135deg, #004d00, #008000);
            color: white;
            padding: 20px;
            text-align: center;
            font-size: 18px;
            font-weight: bold;
            transform: translateY(-100%);
            transition: transform 0.5s ease;
            z-index: 1000;
            box-shadow: 0 2px 20px rgba(0,255,0,0.3);
            border-bottom: 2px solid #00ff00;
        }

        .success-message.show {
            transform: translateY(0);
        }

        .instructions {
            background: rgba(128, 0, 32, 0.2);
            padding: 20px;
            border-radius: 8px;
            margin-bottom: 25px;
            border-left: 4px solid #800020;
            border-right: 4px solid #800020;
        }

        .instructions p {
            margin-bottom: 8px;
            color: #ff9999;
            font-size: 14px;
        }

        .instructions strong {
            color: #ff6666;
            font-size: 16px;
        }

        .contact-examples {
            display: flex;
            gap: 10px;
            margin-top: 5px;
        }

        .contact-example {
            background: rgba(128, 0, 32, 0.3);
            padding: 5px 10px;
            border-radius: 5px;
            font-size: 12px;
            color: #ff9999;
        }

        @media (max-width: 768px) {
            .container {
                padding: 20px;
                margin: 10px;
            }
            
            .logo h1 {
                font-size: 2.5em;
            }
            
            .contact-examples {
                flex-direction: column;
            }
        }
    </style>
</head>
<body>
    <!-- Сообщение об успехе -->
    <div class="success-message" id="successMessage">
        ✅ Заказ успешно оформлен! Свяжемся с вами в ближайшее время
    </div>

    <div class="container">
        <div class="logo">
            <h1>BLAST VAPE</h1>
        </div>
        
        <div class="instructions">
            <p><strong>🚀 ОФОРМЛЕНИЕ ЗАКАЗА</strong></p>
            <p>• Имя (русское или английское)</p>
            <p>• Контакты (телеграм или номер телефона)</p>
            <p>• Пожелания к заказу (обязательно)</p>
        </div>

        <form id="orderForm">
            <div class="form-group">
                <label for="name" class="required">Имя</label>
                <input type="text" id="name" placeholder="Введите ваше имя" required>
            </div>

            <div class="form-group">
                <label for="contacts" class="required">Контакты</label>
                <input type="text" id="contacts" placeholder="Телеграм @username или номер телефона" required>
                <div class="contact-examples">
                    <div class="contact-example">Пример: @username</div>
                    <div class="contact-example">Пример: +375291234567</div>
                </div>
            </div>

            <div class="form-group">
                <label for="wishes" class="required">Пожелания к заказу</label>
                <textarea id="wishes" placeholder="Опишите что вам нужно, модель, характеристики, пожелания..." required></textarea>
            </div>

            <button type="submit" class="btn">
                💨 ЗАКАЗАТЬ
            </button>
        </form>
    </div>

    <script>
        document.getElementById('orderForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const name = document.getElementById('name').value.trim();
            const contacts = document.getElementById('contacts').value.trim();
            const wishes = document.getElementById('wishes').value.trim();
            
            // Валидация
            if (!name || !contacts || !wishes) {
                alert('Заполните все обязательные поля!');
                return;
            }
            
            // Проверка формата контактов
            if (!contacts.includes('@') && !contacts.includes('+')) {
                if (!confirm('Вы уверены в формате контактов? Рекомендуется @username или +375...')) {
                    return;
                }
            }
            
            // Показываем успех
            const successMessage = document.getElementById('successMessage');
            successMessage.classList.add('show');
            
            // Очистка формы
            document.getElementById('orderForm').reset();
            
            // Скрываем сообщение через 5 секунд
            setTimeout(() => {
                successMessage.classList.remove('show');
            }, 5000);
            
            // Логируем заказ (тут можно добавить отправку на сервер)
            console.log('Новый заказ BLAST VAPE:', { 
                name: name, 
                contacts: contacts, 
                wishes: wishes 
            });
        });

        // Валидация в реальном времени
        document.querySelectorAll('input, textarea').forEach(input => {
            input.addEventListener('input', function() {
                if (this.value.trim()) {
                    this.style.borderColor = '#ff0000';
                    this.style.boxShadow = '0 0 10px rgba(255, 0, 0, 0.2)';
                } else {
                    this.style.borderColor = '#800020';
                    this.style.boxShadow = 'none';
                }
            });
        });
    </script>
</body>
</html>
