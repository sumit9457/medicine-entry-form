# medicine-entry-form
/*A simple Medicine Entry Form built with HTML, CSS, and JavaScript.   It allows users to add medicines with details (name, type, quantity, price, expiry date) into a table.   Includes validation, expiry date check, and delete option for managing records.*/
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Medicine Entry Form</title>
  <style>
    /* ====== Global Page Styling ====== */
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background: linear-gradient(to right, #e0f7fa, #e8f5e9);
      margin: 0;
      padding: 30px;
    }

    h2 {
      text-align: center;
      color: #2c3e50;
    }

    /* ====== Form Styling ====== */
    .form-container {
      background: #fff;
      padding: 25px;
      border-radius: 15px;
      box-shadow: 0 6px 16px rgba(0,0,0,0.1);
      width: 420px;
      margin: auto;
      transition: transform 0.2s;
    }

    .form-container:hover {
      transform: translateY(-3px);
    }

    label {
      font-weight: 600;
      display: block;
      margin-top: 12px;
      color: #34495e;
    }

    input, select {
      width: 100%;
      padding: 10px;
      margin-top: 6px;
      border: 1px solid #ccc;
      border-radius: 8px;
      font-size: 14px;
      transition: border-color 0.3s;
    }

    input:focus, select:focus {
      outline: none;
      border-color: #28a745;
      box-shadow: 0 0 5px rgba(40, 167, 69, 0.3);
    }

    .btn {
      margin-top: 18px;
      width: 100%;
      padding: 12px;
      border: none;
      border-radius: 8px;
      background: #28a745;
      color: #fff;
      font-size: 16px;
      cursor: pointer;
      font-weight: bold;
      transition: background 0.3s;
    }

    .btn:hover {
      background: #218838;
    }

    .error {
      color: #e74c3c;
      font-size: 13px;
      margin-top: 2px;
    }

    /* ====== Table Styling ====== */
    .table-container {
      margin: 40px auto;
      width: 95%;
      max-width: 950px;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      background: #fff;
      border-radius: 10px;
      overflow: hidden;
      box-shadow: 0 6px 16px rgba(0,0,0,0.1);
    }

    th, td {
      padding: 12px 15px;
      text-align: center;
      font-size: 14px;
    }

    th {
      background: #28a745;
      color: white;
      font-size: 15px;
    }

    tr:nth-child(even) {
      background: #f9f9f9;
    }

    tr:hover {
      background: #f1f8e9;
    }

    /* ====== Action Buttons ====== */
    .delete-btn {
      background: #dc3545;
      color: #fff;
      border: none;
      padding: 6px 12px;
      border-radius: 6px;
      cursor: pointer;
      font-size: 13px;
      transition: background 0.3s;
    }

    .delete-btn:hover {
      background: #c82333;
    }
  </style>
</head>
<body>

  <!-- ====== Form Section ====== -->
  <div class="form-container">
    <h2>💊 Medicine Entry Form</h2>

    <form id="medicineForm">
      <!-- Medicine Name -->
      <label for="name">Medicine Name</label>
      <input type="text" id="name" name="name">
      <div class="error" id="nameError"></div>

      <!-- Medicine Type -->
      <label for="type">Medicine Type</label>
      <select id="type" name="type">
        <option value="">Select Type</option>
        <option value="Tablet">Tablet</option>
        <option value="Capsule">Capsule</option>
        <option value="Syrup">Syrup</option>
        <option value="Injection">Injection</option>
      </select>
      <div class="error" id="typeError"></div>

      <!-- Quantity -->
      <label for="quantity">Quantity</label>
      <input type="number" id="quantity" name="quantity" min="1">
      <div class="error" id="quantityError"></div>

      <!-- Price -->
      <label for="price">Price (₹)</label>
      <input type="number" id="price" name="price" min="1" step="0.01">
      <div class="error" id="priceError"></div>

      <!-- Expiry Date -->
      <label for="expiry">Expiry Date</label>
      <input type="date" id="expiry" name="expiry">
      <div class="error" id="expiryError"></div>

      <!-- Submit Button -->
      <button type="submit" class="btn">➕ Add Medicine</button>
    </form>
  </div>

  <!-- ====== Table Section ====== -->
  <div class="table-container">
    <h2>📋 Medicine Records</h2>
    <table id="medicineTable">
      <thead>
        <tr>
          <th>Medicine Name</th>
          <th>Type</th>
          <th>Quantity</th>
          <th>Price (₹)</th>
          <th>Expiry Date</th>
          <th>Action</th>
        </tr>
      </thead>
      <tbody>
        <!-- Entries will appear here -->
      </tbody>
    </table>
  </div>

  <script>
    // ====== Form Validation & Data Handling ======
    document.getElementById("medicineForm").addEventListener("submit", function(event) {
      event.preventDefault(); // prevent page reload

      let isValid = true;

      // Clear old errors
      document.querySelectorAll(".error").forEach(e => e.textContent = "");

      // Get form values
      const name = document.getElementById("name").value.trim();
      const type = document.getElementById("type").value;
      const quantity = document.getElementById("quantity").value;
      const price = document.getElementById("price").value;
      const expiry = document.getElementById("expiry").value;

      // ====== Validation ======
      if (name === "") {
        document.getElementById("nameError").textContent = "Medicine name is required.";
        isValid = false;
      }

      if (type === "") {
        document.getElementById("typeError").textContent = "Please select medicine type.";
        isValid = false;
      }

      if (quantity === "" || quantity <= 0) {
        document.getElementById("quantityError").textContent = "Enter a valid quantity.";
        isValid = false;
      }

      if (price === "" || price <= 0) {
        document.getElementById("priceError").textContent = "Enter a valid price.";
        isValid = false;
      }

      const today = new Date();
      const expiryDate = new Date(expiry);
      if (expiry === "" || expiryDate <= today) {
        document.getElementById("expiryError").textContent = "Expiry date must be in the future.";
        isValid = false;
      }

      // ====== If valid, add to table ======
      if (isValid) {
        const table = document.getElementById("medicineTable").getElementsByTagName("tbody")[0];
        const newRow = table.insertRow();

        newRow.insertCell(0).textContent = name;
        newRow.insertCell(1).textContent = type;
        newRow.insertCell(2).textContent = quantity;
        newRow.insertCell(3).textContent = "₹" + parseFloat(price).toFixed(2);
        newRow.insertCell(4).textContent = expiry;

        // Add Delete Button
        const deleteCell = newRow.insertCell(5);
        const deleteBtn = document.createElement("button");
        deleteBtn.textContent = "Delete";
        deleteBtn.classList.add("delete-btn");
        deleteBtn.onclick = function () {
          if (confirm("Are you sure you want to delete this record?")) {
            newRow.remove();
          }
        };
        deleteCell.appendChild(deleteBtn);

        // Reset form
        document.getElementById("medicineForm").reset();
      }
    });
  </script>

</body>
</html>

