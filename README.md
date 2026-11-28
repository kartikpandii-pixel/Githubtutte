<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cafe Aroma - Digital Menu</title>
    <style>
        * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
        body { background-color: #faf6f0; color: #2c1e16; padding-bottom: 95px; }
        
        /* Cafe Header */
        .header { background: linear-gradient(135deg, #3e2723, #6d4c41); color: #fff8e1; padding: 22px 15px; text-align: center; border-bottom-left-radius: 24px; border-bottom-right-radius: 24px; box-shadow: 0 4px 12px rgba(62, 39, 35, 0.2); }
        .header h1 { font-size: 25px; letter-spacing: 0.5px; margin-bottom: 5px; }
        .header p { font-size: 13px; color: #efebe9; }
        .table-badge { display: inline-block; background: rgba(255, 248, 225, 0.18); border: 1px solid rgba(255, 248, 225, 0.35); padding: 4px 14px; border-radius: 20px; font-size: 13px; font-weight: bold; margin-top: 10px; }

        /* Category Tabs */
        .tabs { display: flex; overflow-x: auto; gap: 10px; padding: 15px; scrollbar-width: none; }
        .tabs::-webkit-scrollbar { display: none; }
        .tab-btn { background: #fff; color: #4e342e; border: 1px solid #d7ccc8; padding: 8px 16px; border-radius: 20px; font-size: 14px; font-weight: 600; cursor: pointer; white-space: nowrap; transition: 0.2s; }
        .tab-btn.active { background: #4e342e; color: #fff8e1; border-color: #4e342e; }

        /* Menu Items */
        .menu-container { padding: 0 15px; }
        .menu-card { background: #ffffff; border: 1px solid #efebe9; border-radius: 14px; padding: 15px; margin-bottom: 12px; display: flex; justify-content: space-between; align-items: center; box-shadow: 0 2px 6px rgba(62, 39, 35, 0.05); }
        .item-info h3 { font-size: 16px; margin-bottom: 4px; color: #2c1e16; }
        .item-info p { font-size: 12px; color: #795548; margin-bottom: 6px; }
        .item-price { font-size: 15px; font-weight: bold; color: #5d4037; }

        /* Add / Quantity Controls */
        .add-btn { background: #efebe9; color: #3e2723; border: 1px solid #4e342e; padding: 6px 18px; border-radius: 8px; font-weight: bold; cursor: pointer; font-size: 14px; }
        .qty-box { display: flex; align-items: center; gap: 10px; background: #4e342e; color: #fff8e1; padding: 5px 10px; border-radius: 8px; font-weight: bold; }
        .qty-btn { background: none; border: none; color: #fff8e1; font-size: 18px; font-weight: bold; cursor: pointer; width: 20px; }

        /* Bottom Order Bar */
        .bottom-bar { position: fixed; bottom: 0; left: 0; right: 0; background: #2c1e16; color: white; padding: 15px 20px; display: none; justify-content: space-between; align-items: center; box-shadow: 0 -4px 12px rgba(0,0,0,0.18); z-index: 100; }
        .cart-summary span { display: block; font-size: 12px; color: #d7ccc8; }
        .cart-summary strong { font-size: 18px; color: #fff8e1; }
        .whatsapp-btn { background: #25D366; color: white; border: none; padding: 12px 20px; border-radius: 10px; font-size: 15px; font-weight: bold; cursor: pointer; display: flex; align-items: center; gap: 8px; }
    </style>
</head>
<body>

    <div class="header">
        <h1 id="shop-name">Cafe </h1>
        <p id="shop-tagline">Freshly Brewed Coffee, Bites & Vibes</p>
        <div class="table-badge" id="table-display">Table: Walk-in</div>
    </div>

    <div class="tabs" id="category-tabs"></div>
    <div class="menu-container" id="menu-list"></div>

    <div class="bottom-bar" id="bottom-bar">
        <div class="cart-summary">
            <span id="total-items">0 Items</span>
            <strong id="total-price">Rs. 0</strong>
        </div>
        <button class="whatsapp-btn" onclick="sendOrderToWhatsApp()">
            Order on WhatsApp ➤
        </button>
    </div>

    <script>
        // ==========================================
        // CAFE SETTINGS (YAHAN APNI DETAILS BADLEIN)
        // ==========================================
        const SHOP_NAME = "Cafe ";
        const SHOP_TAGLINE = "Freshly Brewed Coffee, Bites & Vibes";
        const WHATSAPP_NUMBER = "9779869503888";
        const CURRENCY = "Rs. ";

        const MENU_DATA = [
            { id: 1, category: "Coffee", name: "Cappuccino", desc: "Rich espresso with steamed milk foam", price: 220 },
            { id: 2, category: "Coffee", name: "Cold Coffee", desc: "Chilled blended coffee with ice cream", price: 260 },
            { id: 3, category: "Coffee", name: "Cafe Latte", desc: "Smooth espresso with velvety steamed milk", price: 210 },
            { id: 4, category: "Snacks & Bites", name: "Cheese Garlic Toast", desc: "Crispy toasted bread with herb butter & cheese", price: 180 },
            { id: 5, category: "Snacks & Bites", name: "Club Sandwich", desc: "Layered toasted sandwich with veggies & fries", price: 320 },
            { id: 6, category: "Snacks & Bites", name: "Peri Peri Fries", desc: "Golden crispy fries tossed in spicy peri peri", price: 190 },
            { id: 7, category: "Desserts", name: "Chocolate Brownie", desc: "Warm fudgy chocolate brownie", price: 240 },
            { id: 8, category: "Coolers", name: "Peach Iced Tea", desc: "Refreshing chilled tea with peach flavor", price: 170 }
        ];
        // ==========================================

        document.title = `${SHOP_NAME} - Digital Menu`;
        document.getElementById("shop-name").innerText = SHOP_NAME;
        document.getElementById("shop-tagline").innerText = SHOP_TAGLINE;

        const urlParams = new URLSearchParams(window.location.search);
        const tableNumber = urlParams.get('table');
        if (tableNumber) {
            document.getElementById("table-display").innerText = `Table No: ${tableNumber}`;
        }

        let cart = {};
        let selectedCategory = "All";

        const categories = ["All", ...new Set(MENU_DATA.map(item => item.category))];
        const tabsContainer = document.getElementById("category-tabs");

        function renderTabs() {
            tabsContainer.innerHTML = categories.map(cat => 
                `<button class="tab-btn ${selectedCategory === cat ? 'active' : ''}" onclick="selectCategory('${cat}')">${cat}</button>`
            ).join('');
        }

        function selectCategory(cat) {
            selectedCategory = cat;
            renderTabs();
            renderMenu();
        }

        function renderMenu() {
            const listContainer = document.getElementById("menu-list");
            const filteredItems = selectedCategory === "All" 
                ? MENU_DATA 
                : MENU_DATA.filter(item => item.category === selectedCategory);

            listContainer.innerHTML = filteredItems.map(item => {
                const qty = cart[item.id] || 0;
                return `
                    <div class="menu-card">
                        <div class="item-info">
                            <h3>${item.name}</h3>
                            <p>${item.desc}</p>
                            <div class="item-price">${CURRENCY}${item.price}</div>
                        </div>
                        <div>
                            ${qty === 0 
                                ? `<button class="add-btn" onclick="updateQty(${item.id}, 1)">ADD</button>`
                                : `<div class="qty-box">
                                     <button class="qty-btn" onclick="updateQty(${item.id}, -1)">-</button>
                                     <span>${qty}</span>
                                     <button class="qty-btn" onclick="updateQty(${item.id}, 1)">+</button>
                                   </div>`
                            }
                        </div>
                    </div>
                `;
            }).join('');
        }

        function updateQty(id, change) {
            cart[id] = (cart[id] || 0) + change;
            if (cart[id] <= 0) delete cart[id];
            renderMenu();
            updateBottomBar();
        }

        function updateBottomBar() {
            let totalItems = 0;
            let totalPrice = 0;

            for (let id in cart) {
                const item = MENU_DATA.find(i => i.id == id);
                totalItems += cart[id];
                totalPrice += item.price * cart[id];
            }

            const bottomBar = document.getElementById("bottom-bar");
            if (totalItems > 0) {
                bottomBar.style.display = "flex";
                document.getElementById("total-items").innerText = `${totalItems} Item${totalItems > 1 ? 's' : ''}`;
                document.getElementById("total-price").innerText = `${CURRENCY}${totalPrice}`;
            } else {
                bottomBar.style.display = "none";
            }
        }

        function sendOrderToWhatsApp() {
            let message = `*New Order - ${SHOP_NAME}*\n`;
            message += tableNumber ? `*Table Number:* ${tableNumber}\n` : `*Order Type:* Counter / Walk-in\n`;
            message += `--------------------------\n`;

            let total = 0;
            for (let id in cart) {
                const item = MENU_DATA.find(i => i.id == id);
                const itemTotal = item.price * cart[id];
                total += itemTotal;
                message += `${cart[id]}x ${item.name} - ${CURRENCY}${itemTotal}\n`;
            }

            message += `--------------------------\n`;
            message += `*Total Bill: ${CURRENCY}${total}*`;

            const whatsappUrl = `https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(message)}`;
            window.open(whatsappUrl, '_blank');
        }

        renderTabs();
        renderMenu();
    </script>
</body>
</html>
