# Ex.07 Restaurant Website
## Date:6/12/2026
## reg no:26012149

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in the given URL.

## PROGRAM:

### index.html
```html
<!DOCTYPE html>
<html>
<head>
  <title>Saffron Leaf Restaurant</title>
  <style>
    body { font-family: Arial, sans-serif; margin: 0; background: #fffdf5; }
    header { background: #12372a; color: white; text-align: center; padding: 25px; }
    nav { background: #f2a900; text-align: center; padding: 10px; }
    nav a { margin: 0 15px; color: #12372a; font-weight: bold; text-decoration: none; }
    section { padding: 25px 10%; }
    h2 { color: #12372a; }
    table { width: 100%; border-collapse: collapse; }
    th, td { border: 1px solid #999; padding: 10px; text-align: left; }
    th { background: #12372a; color: white; }
    footer { background: #12372a; color: white; text-align: center; padding: 15px; }
  </style>
</head>
<body>

  <header>
    <h1>Saffron Leaf Restaurant</h1>
    <p>Fresh food, cooked the way home tastes</p>
  </header>

  <nav>
    <a href="#menu">Menu</a>
    <a href="#services">Services</a>
    <a href="#contact">Contact</a>
  </nav>

  <section id="menu">
    <h2>Our Menu</h2>
    <table>
      <tr>
        <th>Food Item</th>
        <th>Description</th>
        <th>Price</th>
      </tr>
      <tr>
        <td>Chicken Biryani</td>
        <td>Rice cooked with spiced chicken</td>
        <td>Rs. 220</td>
      </tr>
      <tr>
        <td>Masala Dosa</td>
        <td>Dosa with potato filling and chutney</td>
        <td>Rs. 90</td>
      </tr>
      <tr>
        <td>Paneer Butter Masala</td>
        <td>Paneer in creamy tomato gravy</td>
        <td>Rs. 180</td>
      </tr>
      <tr>
        <td>Veg Noodles</td>
        <td>Stir-fried noodles with vegetables</td>
        <td>Rs. 120</td>
      </tr>
    </table>
  </section>

  <section id="services">
    <h2>Our Services</h2>
    <ul>
      <li>Dine In</li>
      <li>Home Delivery</li>
      <li>Party Orders</li>
      <li>Takeaway</li>
    </ul>
  </section>

  <section id="contact">
    <h2>Contact Us</h2>
    <p>Address: 12, Temple Road, Chennai</p>
    <p>Phone: 98765 43210</p>
    <p>Timing: 11:00 AM to 10:00 PM</p>
  </section>

  <footer>
    Copyright &copy; 2026 Saffron Leaf Restaurant
  </footer>

</body>
</html>
```

### models.py
```python
from django.db import models


class MenuItem(models.Model):
    name = models.CharField(max_length=100)
    description = models.TextField(blank=True)
    price = models.DecimalField(max_digits=6, decimal_places=2)
    category = models.CharField(max_length=50)
    available = models.BooleanField(default=True)

    def __str__(self):
        return self.name
```

### admin.py
```python
from django.contrib import admin
from .models import MenuItem


class MenuItemAdmin(admin.ModelAdmin):
    list_display = ('name', 'category', 'price', 'available')
    search_fields = ('name', 'category')
    list_filter = ('category', 'available')


admin.site.register(MenuItem, MenuItemAdmin)
```

## OUTPUT:
![alt text](<Screenshot 2026-12-06 184943-1.png>)

## RESULT:
The program for designing restaurant website using HTML and CSS is completed successfully.
