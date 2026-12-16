# Ex05 Image Carousel
## Date:

## AIM
To create a Image Carousel using React 

## ALGORITHM
### STEP 1 Initial Setup:
Input: A list of images to display in the carousel.

Output: A component displaying the images with navigation controls (e.g., next/previous buttons).

### Step 2 State Management:
Use a state variable (currentIndex) to track the index of the current image displayed.

The carousel starts with the first image, so initialize currentIndex to 0.

### Step 3 Navigation Controls:
Next Image: When the "Next" button is clicked, increment currentIndex.

If currentIndex is at the end of the image list (last image), loop back to the first image using modulo:
currentIndex = (currentIndex + 1) % images.length;

Previous Image: When the "Previous" button is clicked, decrement currentIndex.

If currentIndex is at the beginning (first image), loop back to the last image:
currentIndex = (currentIndex - 1 + images.length) % images.length;

### Step 4 Displaying the Image:
The currentIndex determines which image is displayed.

Using the currentIndex, display the corresponding image from the images list.

### Step 5 Auto-Rotation:
Set an interval to automatically change the image after a set amount of time (e.g., 3 seconds).

Use setInterval to call the nextImage() function at regular intervals.

Clean up the interval when the component unmounts using clearInterval to prevent memory leaks.

## PROGRAM
# app.js
```js
App.js

import React, { useState, useEffect } from "react";

function App() {
  const images = [
    "https://picsum.photos/id/1015/600/300",
    "https://picsum.photos/id/1016/600/300",
    "https://picsum.photos/id/1018/600/300"
  ];

  const [currentIndex, setCurrentIndex] = useState(0);

  const nextImage = () => {
    setCurrentIndex((currentIndex + 1) % images.length);
  };

  const prevImage = () => {
    setCurrentIndex(
      (currentIndex - 1 + images.length) % images.length
    );
  };

  useEffect(() => {
    const interval = setInterval(() => {
      nextImage();
    }, 3000);

    return () => clearInterval(interval);
  });

  return (
    <div style={{ textAlign: "center", marginTop: "50px" }}>
      <h2>Image Carousel</h2>

      <img
        src={images[currentIndex]}
        alt="carousel"
        width="600"
        height="300"
      />

      <br /><br />

      <button onClick={prevImage}>Previous</button>

      <button
        onClick={nextImage}
        style={{ marginLeft: "10px" }}
      >
        Next
      </button>
    </div>
  );
}

export default App;



index.js


import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App";

const root = ReactDOM.createRoot(
  document.getElementById("root")
);

root.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);



```

## OUTPUT
<img width="1516" height="852" alt="image" src="https://github.com/user-attachments/assets/02343438-a9f6-4aff-8ad5-e2c1f20b0e9a" />
<img width="1510" height="846" alt="image" src="https://github.com/user-attachments/assets/37a3b709-04fa-49a7-ab75-531d4a80ed30" />


## RESULT
The program for creating Image Carousel using React is executed successfully.
