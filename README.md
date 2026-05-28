Q ## 1
What is HTML and what is the difference between HTML and HTML5?
HTML (HyperText Markup Language) is the standard language used to create and structure content on the web.
'''<!DOCTYPE html>
<html>
  <head><title>My Page</title></head>
  <body>
    <h1>Hello, World!</h1>
    <p>This is a paragraph.</p>
  </body>
</html>'''
HTML 
Required XHTML-style strict syntax. No native audio/video. No semantic tags like <header>.
HTML 5
Simpler doctype: <!DOCTYPE html>. Native <audio>, <video>, <canvas>. Semantic tags: <header>, <footer>, <article>.

Q ## 2
What are semantic HTML tags? Why are they important?
Semantic tags clearly describe their meaning to both the browser and the developer. 
Importance:
--> Browser understand it in a better way 
Examples:
'''<nav>...</nav>'''

Q ## 3
What is the difference between <div> and <span>  tags?
<div> — block element

<span> — inline element

Q ## 4
Difference between block-level and inline elements?
Block-level
Starts on a new line.

Inline elements
Does NOT start on a new line.

Q ## 5
What is the purpose of the DOCTYPE declaration in HTML?
The <!DOCTYPE> declaration tells the browser which version of HTML the page uses, so it can render it correctly

Q ## 6
What is the difference between id and class attributes?
id — unique identifier
Must be unique per page

class — reusable group
Can be used on many elements

Q ## 7
How do you create a form in HTML? Which input types are commonly used?
<form action="/submit" method="POST">

  <!-- Text inputs -->
  <input type="text"     name="username"   placeholder="Username">
  <input type="email"    name="email"      placeholder="Email">
  <input type="password" name="password"   placeholder="Password">
  <input type="number"   name="age"        min="1" max="100">
  <input type="tel"      name="phone"      placeholder="Phone">
  <input type="url"      name="website">

  <!-- Date/Time -->
  <input type="date">
  <input type="time">
<!-- Choices -->
  <input type="checkbox" name="agree" value="yes"> I agree
  <input type="radio"    name="gender" value="male"> Male
  <input type="radio"    name="gender" value="female"> Female

  <!-- Dropdown -->
  <select name="country">
    <option value="pk">Pakistan</option>
    <option value="us">USA</option>
  </select>

  <!-- Textarea -->
  <textarea name="message" rows="4"></textarea>

  <!-- File upload -->
  <input type="file" name="avatar">

  <!-- Range slider -->
  <input type="range" min="0" max="100" value="50">

  <!-- Submit -->
  <button type="submit">Submit</button>

</form>

Q ## 8
What are meta tags in HTML and why are they used?
<meta> tags go inside <head> and provide metadata — information about the page that isn't displayed to users but is used by browsers, search engines, and social media

Q ## 9
Explain the purpose of the alt attribute in the  tag
The alt (alternative text) attribute provides a text description of an image.

Q ## 10
How do you make an image clickable in HTML?
Wrap the <img> tag inside an <a> (anchor) tag:
<-- Basic clickable image -->
<a href="https://example.com">
  <img src="logo.png" alt="Go to Example site">
</a>


<-- Link to another page on same site -->
<a href="/about.html">
  <img src="team.jpg" alt="Meet our team">
</a>

<-- Image as a button (no navigation) -->
<a href="#" onclick="doSomething()">
  <img src="play-btn.png" alt="Play video">
</a>

Q ## 12
What are data attributes in HTML (data-*)? Where are they used?
data-* attributes let you store custom extra data on any HTML element. They are perfect for passing information to JavaScript without using hidden inputs or global variables.

Q ## 13
What is the purpose of the viewport meta tag in responsive web design?
Without the viewport tag, mobile browsers zoom out to fit the desktop version of a page, making text tiny and unusable