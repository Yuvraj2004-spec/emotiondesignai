# 🎨 Emotion-Based UI Theme Configurations

This project provides **JSON-based theme configurations** for different emotional states such as *joy, calm, neutral, sad, and anxious*.  
Each theme defines a set of **colors, fonts, and layout styles** that can be integrated into web or mobile applications to create mood-adaptive user interfaces.

Features
- 🎉 **Joy Theme** – Vibrant colors, Comic Sans, grid-based layout with lively cards.  
- 😌 **Calm Theme** – Soft colors, Open Sans font, minimal design with rounded edges.  
- ⚪ **Neutral Theme** – Standard layout with grayscale tones and Arial font.  
- 😔 **Sad Theme** – Muted blue-gray colors, Roboto Condensed font, dimmed card edges.  
- 😟 **Anxious Theme** – Red-pink palette, Helvetica Neue font, single-column layout with padding.  


Tech Stack
- **Format:** JSON  
- **Fonts:** Comic Sans MS, Open Sans, Arial, Roboto Condensed, Helvetica Neue  
- **Use Case:** Can be imported into **React, Flutter, or Web projects** for dynamic UI styling.  


📂 Project Structure

Usage
1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/your-repo-name.git
   cd your-repo-name
   
2. import themes from './f1f6c674-7302-46b5-9c00-e204722fa3a1.json';

const currentTheme = themes.joy; // Example: using Joy theme

3. document.body.style.backgroundColor = currentTheme.colors[0];
document.body.style.fontFamily = currentTheme.font;

4. "joy": {
    "colors": ["#FFF176", "#FFEB3B", "#FBC02D"],
    "font": "Comic Sans MS",
    "layout": "Grid-based layout with vibrant cards"
}
