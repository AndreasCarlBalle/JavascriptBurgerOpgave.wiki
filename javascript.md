const order = {
    main: null,
    drink: null,
    side: null,
    dessert: null,
    orderNumber: 1,
    dailySales: 0,
  };
  
  const orderForm = document.getElementById('order-form');
  const orderNumberDisplay = document.getElementById('order-number');
  const dailySalesDisplay = document.getElementById('daily-sales');
  
  function placeOrder(main, drink, side, dessert) {
    order.main = main;
    order.drink = drink;
    order.side = side;
    order.dessert = dessert;
    order.orderNumber++;
    order.dailySales += calculatePrice(main) + calculatePrice(drink) + calculatePrice(side) + calculatePrice(dessert);
    displayOrderSummary();
    displayOrderNumber();
    displayDailySales();
  }
  
  function displayOrderSummary() {
    const orderSummary = document.getElementById('order-summary');
    orderSummary.textContent = `Order: ${order.main}, ${order.drink}, ${order.side}, ${order.dessert}\nTotal: $${order.dailySales}`;
  }
  
  function displayOrderNumber() {
    orderNumberDisplay.textContent = `Order Number: ${order.orderNumber}`;
  }
  
  function displayDailySales() {
    dailySalesDisplay.textContent = `Daily Sales: $${order.dailySales}`;
  }
  
  function calculatePrice(item) {
    switch (item) {
      case 'Big Mac':
        return 25.0;
      case 'Coke':
        return 15.0;
      case 'Fries':
        return 10.0;
      case 'Apple Pie':
        return 20.0;
      default:
        return 0;
    }
  }
  
  orderForm.addEventListener('change', (event) => {
    if (event.target.name === 'item') {
      placeOrder(event.target.value, null, null, null);
    }
  });
  
  orderForm.addEventListener('click', (event) => {
    if (event.target.name === 'add') {
      const selectedItem = event.target.previousElementSibling.value;
      placeOrder(selectedItem, null, null, null);
    }
  });
  
  document.getElementById('order-summary').addEventListener('click', () => {
    order.dailySales = 0;
    displayOrderNumber();
    displayDailySales();
  });