# Ex09 Event Registration Web Application
## Date:08/12/2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Event Registration</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: Arial, Helvetica, sans-serif;
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      background: linear-gradient(180deg, #1768d6 0%, #0d9ee0 55%, #19b4e6 100%);
      padding: 20px;
    }
    .card {
      background: #f7f7f5;
      width: 100%;
      max-width: 440px;
      padding: 36px 34px 38px;
      border-radius: 16px;
      box-shadow: 0 14px 40px rgba(0, 0, 0, 0.22);
    }
    h1 { text-align: center; font-size: 2rem; margin-bottom: 26px; color: #111; }
    input, select {
      width: 100%;
      height: 54px;
      padding: 0 16px;
      margin-bottom: 18px;
      border: 1px solid #d0d0d0;
      border-radius: 6px;
      font-size: 1rem;
      background: #fbfbfb;
      color: #111;
    }
    input:focus, select:focus { outline: none; border: 2px solid #d9a21b; padding: 0 15px; }
    input.bad, select.bad { border-color: #d32f2f; }
    button {
      width: 100%;
      height: 54px;
      background: #1d6ff2;
      color: #fff;
      border: 0;
      border-radius: 6px;
      font-size: 1.05rem;
      font-weight: bold;
      cursor: pointer;
      transition: background .2s, transform .1s;
    }
    button:hover { background: #1558c7; }
    button:active { transform: scale(.98); }
    #msg { margin-top: 16px; text-align: center; font-size: .95rem; min-height: 1.2em; }
    .ok { color: #1a7f37; font-weight: bold; }
    .err { color: #c62828; }
  </style>
</head>
<body>
  <div class="card">
    <h1>Event Registration</h1>
    <form id="regForm" novalidate>
      <input type="text" id="name" placeholder="Full Name">
      <input type="email" id="email" placeholder="Email Address">
      <input type="tel" id="phone" placeholder="Phone Number" maxlength="10">
      <select id="event">
        <option value="">Select Event</option>
        <option>UI/UX Design Bootcamp</option>
        <option>Web Development Workshop</option>
        <option>Hackathon</option>
        <option>Tech Quiz</option>
      </select>
      <button type="submit">Register</button>
    </form>
    <p id="msg" aria-live="polite"></p>
  </div>

  <script>
    const form = document.getElementById('regForm');
    const msg = document.getElementById('msg');
    const fields = ['name', 'email', 'phone', 'event'].map(id => document.getElementById(id));

    function fail(el, text) {
      el.classList.add('bad');
      el.focus();
      msg.className = 'err';
      msg.textContent = text;
    }

    form.addEventListener('submit', function (e) {
      e.preventDefault();
      fields.forEach(f => f.classList.remove('bad'));
      const [name, email, phone, event] = fields;

      if (name.value.trim().length < 3) return fail(name, 'Enter your full name.');
      if (!/^\S+@\S+\.\S+$/.test(email.value.trim())) return fail(email, 'Enter a valid email address.');
      if (!/^[0-9]{10}$/.test(phone.value.trim())) return fail(phone, 'Enter a 10-digit phone number.');
      if (!event.value) return fail(event, 'Select an event.');

      msg.className = 'ok';
      msg.textContent = 'Registered! See you at ' + event.value + ', ' + name.value.trim() + '.';
      form.reset();
    });
  </script>
</body>
</html>
```
## OUTPUT:
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/498eab5b-750a-42f2-8594-d2c1469d95f8" />
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/08c89f57-826e-462c-94ef-71e414b012e3" />

## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
