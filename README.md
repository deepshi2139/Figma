# Ex09 Event Registration Web Application
## Date:12.12.2026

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
FOR PAGE 1:
<!DOCTYPE html>
<html>
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <meta charset="utf-8" />
  <link rel="stylesheet" href="globals.css">
  <link rel="stylesheet" href="styleguide.css">
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="android-medium">
    <p class="EVENTS-TO-BE-HELD">EVENTS TO BE HELD:<br /><br /> DANCING <br /> SINGING<br /> MUSICAL INSTRUMENTS</p>
    <div class="ellipse"></div>
    <p class="text-wrapper">Interested students can enroll their name in the respective events accordingly!!</p>
    <img class="images" src="img/images-2-1.png" />
  </div>
</body>
</html>
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Intel One Mono-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Intel One Mono-Regular";
  src: local("Intel One Mono-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-BoldItalic", "weight": "700", "style": "italic", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Inter-BoldItalic";
  src: local("Inter-BoldItalic");
}
.android-medium {
  background-color: #ffffff;
  width: 100%;
  min-width: 700px;
  min-height: 840px;
  display: flex;
  flex-direction: column;
}

.android-medium .EVENTS-TO-BE-HELD {
  margin-left: 35px;
  height: 250px;
  width: 551px;
  align-self: center;
  margin-top: 60px;
  text-shadow: 0px 4px 4px #0000004c;
  -webkit-text-stroke: 1px #ef5dddc9;
  font-family: "Intel One Mono-Regular", Helvetica;
  font-weight: 400;
  color: var(--iris-100);
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
  box-shadow: var(--m3-elevation-light-5);
}

.android-medium .ellipse {
  margin-left: 116px;
  width: 1px;
  height: 2px;
  margin-top: 34px;
  background-color: #d9d9d9;
  border-radius: 0.5px / 1px;
}

.android-medium .text-wrapper {
  margin-left: 133px;
  width: 401px;
  height: 156px;
  margin-top: 8px;
  text-shadow: 0px 1px 2px #0000004c;
  -webkit-text-stroke: 1px #ffffff;
  font-family: "Inter-BoldItalic", Helvetica;
  font-weight: 700;
  font-style: italic;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
  box-shadow: var(--m3-elevation-dark-1);
}

.android-medium .images {
  margin-left: 292px;
  width: 408px;
  height: 302px;
  margin-top: 28px;
  aspect-ratio: 1.15;
  object-fit: cover;
}
:root {
  --iris-100: rgba(93, 95, 239, 1);
  --m3-elevation-light-5: 0px 4px 4px 0px rgba(0, 0, 0, 0.3),
    0px 8px 12px 6px rgba(0, 0, 0, 0.15);
  --m3-elevation-dark-1: 0px 1px 2px 0px rgba(0, 0, 0, 0.3),
    0px 1px 3px 1px rgba(0, 0, 0, 0.15);
}
FOR PAGE 2:
<!DOCTYPE html>
<html>
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <meta charset="utf-8" />
  <link rel="stylesheet" href="globals.css">
  <link rel="stylesheet" href="styleguide.css">
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="android-medium">
    <p class="EVENT-DAY-AT-SEC"> EVENT DAY <br /> &nbsp;&nbsp;&nbsp;&nbsp; AT SEC</p>
    <img class="images" src="img/images-1-1.png" />
    <img class="vector" src="img/vector-1.svg" />
    <img class="text-on-path" src="img/text-on-path.svg" />
    <img class="welcoming-u-all" src="img/welcoming-u-all.svg" />
    <div class="rectangle"></div>
  </div>
</body>
</html>
.android-medium {
  background-color: #ffffff;
  width: 100%;
  min-width: 700px;
  min-height: 840px;
  display: flex;
  flex-direction: column;
}

.android-medium .EVENT-DAY-AT-SEC {
  margin-left: 175px;
  height: 191px;
  width: 350px;
  margin-top: 50px;
  text-shadow: 0px 4px 4px #0000004c;
  -webkit-text-stroke: 1px #5d5fef;
  font-family: "Intel One Mono-Regular", Helvetica;
  font-weight: 400;
  color: var(--iris-100);
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
  box-shadow: var(--m3-elevation-light-5);
}

.android-medium .images {
  margin-left: 146px;
  width: 408px;
  height: 295px;
  margin-top: 10px;
  aspect-ratio: 1.38;
  object-fit: cover;
}

.android-medium .vector {
  margin-left: 201px;
  width: 298px;
  height: 1px;
  margin-top: 20px;
  object-fit: cover;
}

.android-medium .text-on-path {
  margin-left: 170px;
  width: 360px;
  height: 100px;
  margin-top: 10px;
}

.android-medium .welcoming-u-all {
  margin-left: 180px;
  width: 340px;
  height: 50px;
  margin-top: 10px;
}

.android-medium .rectangle {
  margin-left: 200px;
  width: 300px;
  height: 40px;
  margin-top: 10px;
  background-color: #5d5fef;
  border-radius: 8px;
}
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Intel One Mono-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Intel One Mono-Regular";
  src: local("Intel One Mono-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-BoldItalic", "weight": "700", "style": "italic", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Inter-BoldItalic";
  src: local("Inter-BoldItalic");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Inter-Regular";
  src: local("Inter-Regular");
:root {
  --iris-100: rgba(93, 95, 239, 1);
  --m3-elevation-light-5: 0px 4px 4px 0px rgba(0, 0, 0, 0.3),
    0px 8px 12px 6px rgba(0, 0, 0, 0.15);
  --m3-elevation-dark-1: 0px 1px 2px 0px rgba(0, 0, 0, 0.3),
    0px 1px 3px 1px rgba(0, 0, 0, 0.15);
}
FOR PAGE 3:
<!DOCTYPE html>
<html>
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <meta charset="utf-8" />
  <link rel="stylesheet" href="globals.css">
  <link rel="stylesheet" href="styleguide.css">
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="android-medium">
    <div class="text-wrapper">Saveetha engineering college</div>
    <img class="images" src="img/images-1.png" />
    <div class="div">Login</div>
    <div class="overlap-group">
      <div class="text-wrapper-2">No. 1 Engineering college in chennai</div>
    </div>
  </div>
</body>
</html>
.android-medium {
  background-color: #ffffff;
  width: 100%;
  min-width: 700px;
  min-height: 840px;
  display: flex;
  flex-direction: column;
}

.android-medium .text-wrapper {
  margin-left: 200px;
  height: 40px;
  width: 300px;
  margin-top: 50px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .images {
  margin-left: 146px;
  width: 408px;
  height: 300px;
  margin-top: 30px;
  aspect-ratio: 1.36;
  object-fit: cover;
}

.android-medium .div {
  margin-left: 310px;
  width: 80px;
  height: 40px;
  margin-top: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: #5d5fef;
  color: #ffffff;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  font-size: 16px;
  border-radius: 8px;
}

.android-medium .overlap-group {
  margin-left: 175px;
  width: 350px;
  height: 100px;
  margin-top: 40px;
  border-radius: 50px;
  background-color: #d9d9d9;
  display: flex;
  align-items: center;
  justify-content: center;
}

.android-medium .text-wrapper-2 {
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 14px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}
```


## OUTPUT:
LAYOYUT 1:
<img width="650" height="663" alt="Screenshot 2026-12-12 202822" src="https://github.com/user-attachments/assets/34a21d82-71a9-4a84-9340-6e7a1f6bbaaf" />


LAYOUT 2:
<img width="575" height="657" alt="Screenshot 2026-12-12 202831" src="https://github.com/user-attachments/assets/cd15b3e1-960a-4381-86ee-e49b7790272d" />

LAYOUT 3:
<img width="574" height="649" alt="Screenshot 2026-12-12 202839" src="https://github.com/user-attachments/assets/3493d11b-c7a6-4d01-bb20-886c7d9f32c5" />





## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
