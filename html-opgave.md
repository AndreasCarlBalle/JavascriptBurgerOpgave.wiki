<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>McDonald's Ordering System</title>
  <style>
    body {
      font-family: Arial, sans-serif;
    }
    .order-form {
      width: 50%;
      margin: 40px auto;
      padding: 20px;
      border: 1px solid #ccc;
      border-radius: 10px;
      box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
    }
    .order-form label {
      display: block;
      margin-bottom: 10px;
    }
    .order-form input, .order-form select {
      width: 100%;
      height: 30px;
      margin-bottom: 20px;
      padding: 2px;
      border: 1px solid #ccc;
    }
    .order-form button[type="submit"] {
      background-color: #4CAF50;
color: #fff;
      padding: 10px 20px;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }
    .order-form button[type="submit"]:hover {
      background-color: #3e8e41;
    }
    .order-summary {
      margin-top: 20px;
      padding: 20px;
      border: 1px solid #ccc;
      border-radius: 10px;
      box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
    }
    .order-number {
      position: fixed;
      bottom: 20px;
      left: 20px;
      background-color: #f9f9f9;
      padding: 10px;
      border: 1px solid #ccc;
      border-radius: 5px;
      box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
    }
    .daily-sales {
      position: fixed;
      bottom: 20px;
      right: 20px;
      background-color: #f9f9f9;
      padding: 10px;
      border: 1px solid #ccc;
      border-radius: 5px;
      box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
    }
  </style>
</head>
<body>
  <h1>McDonald's Ordering System</h1>
  <div class="order-form">
    <label for="item">Select an item:</label>
    <select id="item">
      <option value="Big Mac">Big Mac - $25.0</option>
      <option value="Coke">Coke - $15.0</option>
      <option value="Fries">Fries - $10.0</option>
      <option value="Apple Pie">Apple Pie - $20.0</option>
    </select>
    <button type="submit">Add to Order</button>
  </div>
  <div class="order-summary" id="order-summary">
    <h2>Order Summary:</h2>
    <p id="order-summary-text"></p>
  </div>
  <div class="order-number" id="order-number"></div>
  <div class="daily-sales" id="daily-sales"></div>
</body>
</html>