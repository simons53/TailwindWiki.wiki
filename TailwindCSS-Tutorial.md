# Introduction to TailwindCSS

![tailwind-css](https://github.com/user-attachments/assets/a8bd6bc8-dc21-409e-af52-ee78cec58a2a)

 <br>
Tailwind CSS is a modern utility-first CSS framework designed for building responsive and customizable web interfaces. It differs from Bootstrap, as element classes such as buttons are not predefined. Instead, it uses CSS classes that are used to style elements. TailwindCSS is like a big box of ready-made “Lego pieces” for website styling. Each class is one small piece, like padding, color, or text size, and you snap them together to build buttons, layouts, and entire pages without writing a bunch of CSS.
<br>
<br>

In this tutorial, a base HTML page will be provided, though Tailwind can be added to any existing webpages. If you'd like to use your own webpage, just insert the link below to the head of your webpage, and start coding!
<br>
<br>

```html
<link href="https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css" rel="stylesheet">
```

<br>
But for the purposes of this tutorial, we'll provide the HTML for you! 

# Learning Objectives
After participating in this session, students will be able to:
1. Set up TailwindCSS locally in a project.

1. Use utility classes to style text, colors, spacing, and layouts.

1. Make pages responsive with Tailwind’s screen-size modifiers (sm:, md:, lg:).

1. Build common UI elements like buttons, cards, navbars, and forms.

1. Create a simple landing page with at least one custom component.

# Before Starting
In this tutorial, we will be using Visual Studio Code, a source code editor. Additionally, Live Server is the add-on we will be using to view our webpage live. If these are not already downloaded on your computer, you should download them now.
<br>
* [Download VS Code for Windows, Linux, and macOS](https://code.visualstudio.com/download)

* [Download Live Server for VS Code](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer)
<br>

If deciding to follow this tutorial, you should have a computer that can run these sites. Simililarly, you should have some knowledge of HTML. But since this is pretty simple, you don't need much training to get started!



# Opening an HTML File

To start using Tailwind without an existing webpage, you'll need an HTML file. Provided below is a bare-bones HTML page ready to be edited! Just open an empty folder in VS Code, and create a file named index.html. Once you have your file opened, copy and paste the text below:
<br>

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Tailwind Demo</title>

    <!-- CDN Linked Tailwind Stylesheet -->
    <link href="https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css" rel="stylesheet">

</head>
<body class="min-h-screen bg-gray-100 p-6">
    <h1>Hello Tailwind!</h1>
    <p>Edit classes in the HTML and refresh to see changes.</p>
</body>
</html>
```

To view what your webpage looks like with no styling, run your page locally or with Live Server. This can be found at the bottom of the VS Code Window, labeled with the words Go Live. (If it's not visible, check that it has been downloaded properly in the [extensions](https://code.visualstudio.com/api/get-started/your-first-extension) tab on the side of the window.) <br>
<img width="510" height="21" alt="Screenshot 2025-09-16 175254" src="https://github.com/user-attachments/assets/923b6032-d36b-4b30-b6d7-a0eb9b9df3b7" />
<br>
You should get a page that looks something like this: 
<br>
<br>
<img width="464" height="462" alt="Screenshot 2025-09-16 175446" src="https://github.com/user-attachments/assets/f393afa5-be10-44ef-a31d-ec058b442a52" />


Notice the lack of styling--this will change soon!

# Styling Text

Let's start simple. To change the color and size of our header, let's add a class to our existing h1 tag. Right now, your page says:
<br>

```html
 <h1>Hello Tailwind!</h1>
```


To change this, edit your code so that our header is assigned a class:
<br>

```html
 <h1 class="text-3xl font-bold text-blue-600 text-center">Hello Tailwind!</h1>
```
<br> 

Now, your page should look like this!
<br>
<br>
<img width="955" height="250" alt="Screenshot 2025-09-16 180724" src="https://github.com/user-attachments/assets/d4702995-787b-49f2-957a-4aac3136bda1" />
<br>

But what is this class really doing?
* text-3x1 → makes your text bigger!
* font-bold → makes your text **bolder!**
* text-blue-600 → makes your text blue!
* text-center → makes your text centered!

Try changing text-3x1 to text-4x1. What changes do you see?

<br>
We can edit more than just headers, though. Let's try changing our paragraph text now!
<br>
On the line below the header that we just changed, replace it with this:

```html
<p class="mt-4 text-gray-700 text-center">Edit classes in the HTML and refresh to see changes.</p>
```
<br>
Look what we have now:
<br>
<br>
<img width="593" height="216" alt="Screenshot 2025-09-16 181546" src="https://github.com/user-attachments/assets/6fea2c97-281e-4231-8ce4-dc546d3b5fde" />
<br>

The only difference in this class is our text color, margin, and centering!
* mt-4 → adds margin on top
* text-gray-700 → makes the text gray

Try changing mt-4 to mt-10. What changes do you see?

# Adding a Button
The possibilities with TailwindCSS don't stop with just text. Why don't we try adding a button? Below your p class, add a button tag now! It should look like this: 

<br>
<img width="821" height="284" alt="image" src="https://github.com/user-attachments/assets/071814f5-b955-424d-bb18-048a0a06abd0" />
<br>

Now let's add a class. Change the button you just added to this:
<br>
<br>

```html
<button class="px-4 py-2 bg-green-500 text-white rounded hover:bg-green-600">
  Click Me
</button>
```
<br>
This adds a button to your webpage! To make sure it flows well with the rest of the page, let's wrap it in a flex. You can do this by surrounding it with a div. <br>
<br>

```html
<div class="flex justify-center mt-6">
  <button class="px-4 py-2 bg-green-500 text-white rounded hover:bg-green-600">
    Click Me
  </button>
</div>
```
<br>
Now, your page should look like this!
<br>
<br>
<img width="462" height="231" alt="Screenshot 2025-09-16 182817" src="https://github.com/user-attachments/assets/ceb68072-247b-49e9-b358-93edaaaf1eb5" />
<br>

Curious what everything does?
* px-4 py-2 → adds padding to the button
* bg-green-500 → adds a green background
* text-white → makes the text white
* rounded → rounds the corners
* hover:bg-green-600 → adds a hover color

Try changing bg-green-500 to bg-red-500. What changes do you see?

# Responsivity
Now let's make our page responsive! But what does that mean?
<br>
Responsive web design is a tool that allows a website to automatically adapt its layout, content, and appearance to fit the screen size and orientation of the device it's being viewed on. It's important to add responsive elements to all of your web pages.

```html 
<h2 class="text-2xl md:text-4xl font-semibold">Resize the window!</h2>
```
<br>
Now view your page live, and try shrinking the window. What happens?
<br>
Want to know what's really happening when you add this class?
* text-2xl → default size of your text.
* md:text-4xl → when the screen is “medium” size or bigger, the text changes to extra large.
* font-semibold → makes text slightly bold.

# Finishing Up
Now you have a webpage completed with TailwindCSS styling! In this training module, we learned how to set up TailwindCSS, use utility classes to style text, colors, spacing, and layouts, make pages responsive with Tailwind’s screen-size modifiers, build common UI elements like buttons, cards, navbars, and forms, and create a simple landing page with at least one custom component.

<br>
There are many more things that Tailwind can do, so if you ever want to expand your knowledge, try adding it to your existing HTML pages. See how creative you can get! If you'd like to share your finished code, feel free to push it to GitHub!
<br>

# Lab Assignment

Now try some on your own! Using these starter files, do your best to style a navbar, hero section, card grid, or a simple form on your own.

A) Navbar (flex layout)

```html 
<nav class="bg-white shadow mb-6">
  <div class="max-w-4xl mx-auto px-4 py-3 flex items-center justify-between">
    <a class="text-xl font-bold text-blue-600" href="#">Brand</a>
    <ul class="flex gap-4 text-gray-700">
      <li><a class="hover:text-blue-600" href="#">Home</a></li>
      <li><a class="hover:text-blue-600" href="#">Features</a></li>
      <li><a class="hover:text-blue-600" href="#">Contact</a></li>
    </ul>
  </div>
</nav>

```

B) Hero section

```html
<section class="max-w-4xl mx-auto bg-white rounded-lg shadow p-8 text-center">
  <h2 class="text-3xl font-bold text-gray-900">Build faster with Tailwind</h2>
  <p class="text-gray-600 mt-2">Utility classes = less CSS, more speed.</p>
  <div class="mt-4">
    <a class="inline-block bg-blue-600 text-white px-5 py-2 rounded hover:bg-blue-700"
       href="#">Get Started</a>
  </div>
</section>

```

C) Card grid (responsive)

```html
<section class="max-w-4xl mx-auto mt-8 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
  <article class="bg-white rounded-lg shadow p-4">
    <h3 class="text-lg font-semibold">Card Title</h3>
    <p class="text-gray-600 mt-1">Short description goes here.</p>
    <button class="mt-3 bg-green-500 text-white px-4 py-2 rounded hover:bg-green-600">Action</button>
  </article>
  <!-- duplicate article 2–3 times and tweak text -->
</section>
```

D) Simple form

```html
<form class="max-w-md mx-auto mt-10 bg-white rounded-lg shadow p-6 space-y-4">
  <div>
    <label class="block text-sm font-medium text-gray-700">Name</label>
    <input class="mt-1 w-full border border-gray-300 rounded px-3 py-2 focus:outline-none focus:ring-2 focus:ring-blue-500"
           type="text" placeholder="Your name">
  </div>
  <div>
    <label class="block text-sm font-medium text-gray-700">Email</label>
    <input class="mt-1 w-full border border-gray-300 rounded px-3 py-2 focus:outline-none focus:ring-2 focus:ring-blue-500"
           type="email" placeholder="[you@example.com](mailto:you@example.com)">
  </div>
  <button class="w-full bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700">Send</button>
</form>
```

# TailWindCSS Cheatsheet
Curious what else you can do with Tailwind? Below is a cheatsheet so that you can practice on your own!
<br>

###  Text & Fonts
- text-sm, text-base, text-lg, text-xl, text-2xl ... up to text-9xl
- font-thin → font-extrabold
- italic, not-italic
- uppercase, lowercase, capitalize
<br>

### Colors
- Text: text-red-500, text-green-700, text-gray-900
- Background: bg-blue-500, bg-purple-200, bg-gray-100
- Borders: border, border-red-500
- Scale: 50 (light) → 900 (dark)
<br>

### Spacing
- Padding: p-2, px-4, py-6
- Margin: m-2, mx-4, mt-6
- Scale: 0, 0.5, 1, 2, 3 ... up to 96
<br>

### Layout
- Flex: flex, flex-col, flex-row
justify-start, justify-center, justify-between
items-start, items-center, items-end
- Grid: grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3
gap-2, gap-4, gap-6
<br>

### Borders, Radius, Shadows
- Borders: border, border-2, border-gray-300
- Radius: rounded, rounded-md, rounded-lg, rounded-full
- Shadows: shadow-sm, shadow, shadow-md, shadow-lg, shadow-xl
<br>

### Responsive Design
- sm: (≥640px), md: (≥768px), lg: (≥1024px), xl: (≥1280px), 2xl: (≥1536px)
Example: text-xl sm:text-2xl md:text-4xl lg:text-6xl
<br>

### States (Variants)
- hover:, focus:, active:, disabled:
Example: hover:bg-blue-700 active:bg-blue-800
<br>

### Width & Height
- Width: w-1/2, w-full, w-screen, max-w-sm
- Height: h-12, h-64, h-screen
<br>

### Quick Tips
- Stack classes: bg-blue-500 text-white px-4 py-2 rounded-lg shadow-lg
- Play with numbers: works for spacing, text, colors, shadows
- Responsive first: base class → override with sm:, md:, lg:

# Training Module Video
Want to see TailwindCSS in action? Watch the video [here](https://drive.google.com/file/d/1z3hWr1VaHK55U55k38AC8IOKAlDfcBNE/view?usp=drivesdk) for a video tutorial!
# Training Module Quiz
Take a quiz on what you've learned [here](https://docs.google.com/forms/d/e/1FAIpQLSfsaOjVvVi294g2jwDaRCVQcxZ1zdTQE5Jcbi8rZyq8kyYHEA/viewform?usp=dialog)!




