## How to setup Tailwind CSS

Step 1: Run the following Command

```
npm install tailwindcss @tailwindcss/cli
```

Step 2: Create a file named input.css inside src folder or outside and paste this

```
@import "tailwindcss";
```

Step 3:  Run the following Command Which will automatically create output.css

```
npx @tailwindcss/cli -i ./src/input.css -o ./src/output.css --watch
```

Step 3: Add your compiled CSS file to the <head> and start using Tailwind’s utility classes to style your content.

```
<link href="./src/output.css" rel="stylesheet">
```