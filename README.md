# 59<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>JKS Group of Business</title>
<style>
  body {
    font-family: Arial, sans-serif;
    background: #23272f;
    color: #fff;
    margin: 0;
    padding: 0;
  }
  header {
    text-align: center;
    margin: 40px 0 20px 0;
  }
  h1 {
    margin: 0 0 12px 0;
    color: #16d5fe;
    font-size: 2.3em;
    letter-spacing: 1px;
    font-weight: bold;
  }
  .module-container {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 22px;
    margin-bottom: 30px;
  }
  .module-btn {
    background: #262B36;
    border: 2.2px solid #ffe066;
    border-radius: 12px;
    padding: 26px 30px;
    color: #ffe066;
    font-size: 1.08em;
    min-width: 230px;
    text-align: center;
    cursor: pointer;
    font-weight: bold;
    transition: background 0.18s, color 0.18s, box-shadow 0.15s;
    margin-bottom: 10px;
    box-shadow: 0 0 18px rgba(255,224,102,0.2);
  }
  .module-btn:hover, .module-btn.active {
    background: #ffe066;
    color: #23272f;
    box-shadow: 0 0 24px 2px #ffe066;
  }
  .services-list {
    background: #262b36;
    border-radius: 10px;
    margin: 0 auto 30px auto;
    box-shadow: 0 0 16px #1112;
    max-width: 500px;
    padding: 22px 30px 8px 30px;
    display: none;
    color: #fff;
  }
  .services-list.active {
    display: block;
  }
  .services-list h2 {
    color: #16d5fe;
    margin-top: 0;
    font-size: 1.4em;
    border-bottom: 1.2px solid #1eb1f7;
    padding-bottom: 7px;
    margin-bottom: 13px;
    letter-spacing: 0.4px;
  }
  .services-list ul {
    margin: 0;
    padding: 0 0 10px 18px;
    font-size: 1.04em;
  }
  .services-list li {
    margin-bottom: 9px;
  }
  .form-block {
    margin-top: 14px;
    padding: 13px;
    background: #23272f;
    border-radius: 8px;
    box-shadow: 0 1px 6px #0004;
  }
  label {color: #ffe066;}
  input, textarea {
    width: 100%;
    margin: 5px 0 11px 0;
    padding: 8px;
    border-radius: 4px;
    border: 1.2px solid #d2d1ce;
    background: #1c2027;
    color: #eee;
  }
  button[type=submit] {
    background: #16d5fe;
    color: #1b232d;
    font-size: 1em;
    border: none;
    border-radius: 5px;
    padding: 8px 16px;
    font-weight: bold;
    cursor: pointer;
    transition: background 0.15s;
  }
  button[type=submit]:hover {
    background: #ffe066;
    color: #23272f;
  }
  a.whatsapp-link {color: #25D366; font-weight: bold; text-decoration: none;}
  .map-container {
    width: 100%;
    max-width: 440px;
    height: 250px;
    background: #444950;
    border-radius: 8px;
    margin: 18px auto 30px auto;
    display: flex;
    justify-content: center;
    align-items: center;
    color: #ffe066;
    font-weight: bold;
    box-shadow: 0 1px 9px #0005;
  }
</style>
</head>
<body>

<header>
  <h1>JKS Group of Business</h1>
</header>

<div class="module-container">
  <div class="module-btn" onclick="showServices('ecommerce')">My E-commerce</div>
  <div class="module-btn" onclick="showServices('events')">Events & Catering</div>
  <div class="module-btn" onclick="showServices('courier')">Courier & Ride Booking</div>
  <div class="module-btn" onclick="showServices('jobs')">Job Consultancy & Services</div>
  <div class="module-btn" onclick="showServices('travels')">Tours & Travels</div>
  <div class="module-btn" onclick="showServices('realestate')">Real Estate & Construction</div>
  <div class="module-btn" onclick="showServices('investment')">Investment & Business</div>
  <div class="module-btn" onclick="showServices('loans')">Loans & Insurance</div>
  <div class="module-btn" onclick="showServices('homeservices')">Home Services</div>
  <div class="module-btn" onclick="showServices('advertising')">Advertising & Survey</div>
  <div class="module-btn" onclick="showServices('recharge')">Recharge & Bill Payment</div>
</div>

<!-- E-commerce -->
<div id="ecommerce" class="services-list">
  <h2>My E-commerce</h2>
  <ul>
    <li>Groceries – Rice, Pulses, Spices, Oils, Snacks</li>
    <li>Food Products – Home foods, Bakery, Frozen, Sweets</li>
    <li>Pharmacy – Medicines, Health Supplements</li>
    <li>Order & Delivery integration (WhatsApp)</li>
  </ul>
</div>

<!-- Events & Catering -->
<div id="events" class="services-list">
  <h2>Events & Catering</h2>
  <ul>
    <li>Packages (Birthday, Wedding, Corporate – price, open details form on order)</li>
    <li>Customized: Select multiple – Garlands & Accessories, Decoration Items, Games, Clothing, Jewellery, Makeup, Mehendi, Photography, Anchors & Artists, Return Gifts, etc. (“+”, then Place Order asks for details)</li>
    <li>Premium: Photography/Videography, Stage/Sound, Guest Houses, Caterers, Tattoos, Valetting (“+”, Place Order asks for details)</li>
  </ul>
</div>

<!-- Courier & Ride Booking -->
<div id="courier" class="services-list">
  <h2>Courier & Ride Booking</h2>
  <ul>
    <li>Courier package pickup & drop</li>
    <li>City & Intercity Delivery</li>
    <li>Parcel Tracking</li>
    <li>Bike/Car/Auto Booking</li>
    <li>Ride Price Estimation</li>
  </ul>
</div>

<!-- Job Consultancy & Services -->
<div id="jobs" class="services-list">
  <h2>Job Consultancy & Services</h2>
  <ul>
    <li>My App Job, Local, Non-Local, All Jobs</li>
    <li>Job postings (Add/Display)</li>
    <li>Location-based PG, Rental Rooms listing, Search/Filter & Add/Display options</li>
  </ul>
</div>

<!-- Tours & Travels -->
<div id="travels" class="services-list">
  <h2>Tours & Travels</h2>
  <ul>
    <li>Holiday Packages</li>
    <li>Outstation & Pilgrimage Tours</li>
    <li>Bus, Train, Cab Booking</li>
    <li>Itinerary Planning</li>
    <li>Customized Tour Services</li>
  </ul>
</div>

<!-- Real Estate & Construction -->
<div id="realestate" class="services-list">
  <h2>Real Estate & Construction</h2>
  <ul>
    <li>Property Buying/Selling & Rental</li>
    <li>Land & Plot Deals</li>
    <li>Construction & Renovation</li>
    <li>Home/Commercial Space Leasing</li>
    <li>Legal & Valuation Assistance</li>
  </ul>
</div>

<!-- Investment & Business -->
<div id="investment" class="services-list">
  <h2>Investment & Business</h2>
  <ul>
    <li>Investment: Real estate, gold, events, plots, property, shops (add/display etc.)</li>
    <li>Business: Buy/Sell Second-hand Cars/Bikes/Mobiles (Sell/Buy option); Documentation, GST, food licenses, Franchise services</li>
  </ul>
</div>

<!-- Loans & Insurance -->
<div id="loans" class="services-list">
  <h2>Loans & Insurance</h2>
  <ul>
    <li>Personal, Home & Vehicle Loans</li>
    <li>Loan Consultation</li>
    <li>Health & Life Insurance</li>
    <li>Property & Vehicle Insurance</li>
    <li>EMI Calculation & Approval Assistance</li>
  </ul>
</div>

<!-- Home Services -->
<div id="homeservices" class="services-list">
  <h2>Home Services & Accessories</h2>
  <ul>
    <li>Electrician, Plumber, Carpenter, Painter, Technician</li>
    <li>Appliance Repair/Service</li>
    <li>Mobile Repair, CC Camera Installation</li>
    <li>Car/Bike Wash & Repair</li>
    <li>Helpers (maid, shifting, handyman)</li>
    <li>Core trolor (home cleaning, pest control)</li>
    <li>Barber Shop (male/female, home calls)</li>
    <li>Home laundry & shifting service</li>
    <li>Accessories (car, bike, tools, etc.)</li>
    <li>Home Tutor, Yoga/Fitness Trainers</li>
  </ul>
</div>

<!-- Advertising & Survey -->
<div id="advertising" class="services-list">
  <h2>Advertising & Survey</h2>
  <ul>
    <li>Influencer Marketing, Social Media Marketing</li>
    <li>Banner Ads (Pamphlet, Posters, Cycling, Drone, Vehicle, Poster on walls)</li>
    <li>Video Making & Editing, Poster Design</li>
    <li>Voice Over, Pamphlet Distribution</li>
    <li>Advertising Service Submission Form</li>
  </ul>
  <div class="form-block">
    <form id="adForm">
      <label for="adType">Service Type</label>
      <input type="text" id="adType" name="adType" required />
      <label for="adInfo">Details</label>
      <textarea id="adInfo" name="adInfo" required></textarea>
      <button type="submit">Submit Advertising Inquiry</button>
    </form>
  </div>
</div>

<!-- Recharge & Bill Payment -->
<div id="recharge" class="services-list">
  <h2>Recharge & Bill Payment</h2>
  <ul>
    <li>Mobile Recharge (All Networks)</li>
    <li>Utility Payments (Electricity, Water, Gas)</li>
    <li>DTH Recharge</li>
    <li>Postpaid & Broadband Bill Payment</li>
  </ul>
  <div class="form-block">
    <form id="rechargeForm">
      <label for="mobileNum">Mobile/Account Number</label>
      <input type="text" id="mobileNum" name="mobileNum" required />
      <label for="rechargeAmt">Amount (₹)</label>
      <input type="number" id="rechargeAmt" name="rechargeAmt" required />
      <button type="submit">Pay Now</button>
    </form>
  </div>
</div>

<!-- WhatsApp Order -->
<div class="services-list active" id="contact">
  <h2>Contact & Order</h2>
  <p>WhatsApp us: <a class="whatsapp-link" href="https://wa.me/918977143043" target="_blank">8977143043</a></p>
  <div class="form-block">
    <form id="orderForm">
      <label for="customerName">Name</label>
      <input type="text" id="customerName" name="customerName" required />
      <label for="customerMobile">Mobile Number</label>
      <input type="tel" id="customerMobile" name="customerMobile" required />
      <label for="orderDetails">Order Details</label>
      <textarea id="orderDetails" name="orderDetails" required></textarea>
      <label for="deliveryAddress">Delivery Address</label>
      <textarea id="deliveryAddress" name="deliveryAddress" required></textarea>
      <button type="submit">Submit Order</button>
    </form>
  </div>
  <div class="map-container">
    Google Maps will be integrated here for delivery tracking/location.
  </div>
</div>

<script>
  function showServices(id) {
    var allLists = document.querySelectorAll('.services-list');
    allLists.forEach(function(list) {
      list.classList.remove('active');
    });
    var btns = document.querySelectorAll('.module-btn');
    btns.forEach(function(btn){btn.classList.remove("active");})
    document.getElementById(id).classList.add('active');
    event.target.classList.add("active");
    document.getElementById("contact").classList.remove('active');
  }
  // Basic alert for all forms
  document.querySelectorAll('form').forEach(form => {
    form.addEventListener('submit', function(e) {
      e.preventDefault();
      alert('Request/Order Submitted!');
    });
  });
</script>

</body>
</html>
