# 📸 Insta Reels Feature - HTML | CSS | JavaScript

A smooth, modern, Instagram-style Reels UI built entirely with **HTML, CSS, and Vanilla JavaScript**.
Scroll-snap, autoplay videos, like/comment/share UI, follow buttons - everything recreated beautifully.

---

## 🚀 Live Demo

👉 **Live Link:** 

[https://dileep-kumawat.github.io/Insta-Reel-Feature-using-html-css-and-js/](https://dileep-kumawat.github.io/Insta-Reel-Feature-using-html-css-and-js/)

---

## 🎥 Demo Video


[click to watch](https://youtu.be/xkCU6FeCr0Q)

---

## 🖼️ Project Preview

![Preview](./preview.png)

---

## 📂 Project Structure

```
📁 Insta-Reels/
│── index.html        # Main HTML file
│── style.css         # UI styling + responsive layout
│── script.js         # Reels data + dynamic card generation
│── /reels/           # Folder containing MP4 videos
```

---

## ✨ Features

✔ Smooth **vertical scroll-snap UI** like Instagram
✔ Auto-play / loop background videos
✔ Dynamic reels loaded from JS array
✔ Like / Comment / Share icons
✔ Follow / Unfollow button
✔ Real user profile thumbnails
✔ Responsive design (mobile-friendly)
✔ Gradient overlay & modern UI components

---

## 🛠️ Technologies Used

* **HTML5** – Structure
* **CSS3** – UI, animations, responsive layout
* **JavaScript (Vanilla)** – Reels rendering + interaction
* **Remix Icons** – Beautiful icon pack

---

## 📜 How It Works

Your `script.js` dynamically generates each reel:

* Fetches data from an array of reel objects
* Injects HTML into the `#reels` container
* Each reel contains:

  * Video
  * User details
  * Caption
  * Like / Comment / Share / Menu icons

This allows you to easily add more reels by just extending the array.

---

## 📸 Example Reel Data (from script.js)

```js
{
    username: "frontend.ninja",
    likeCount: 22150,
    isLiked: false,
    commentCount: 612,
    shareCount: 138,
    isFollowed: true,
    caption: "When flexbox finally aligns the way you wanted 😭🔥",
    video: "./reels/video3.mp4",
    userprofile: "https://images.unsplash.com/photo-1552374196-c4e7ffc6e126"
}
```

---

## 🧪 How to Run Locally

1. Download or clone the repository

   ```bash
   git clone https://github.com/Dileep-kumawat/Insta-Reel-Feature-using-html-css-and-js.git
   ```
2. Open `index.html` in your browser
3. Done 🙌

---

## 🤝 Contributing

Pull requests and suggestions are welcome!

---

## 🧑‍💻 Author

👤 **Dileep kumawat**
- 📧 [dileepkumawat525@gmail.com](mailto:dileepkumawat525@gmail.com)
- 🔗 [LinkedIn](https://www.linkedin.com/in/dileep-kumawat/)

---

## ⭐ Show Your Support

If you like this project, consider giving it a **⭐ on GitHub**!