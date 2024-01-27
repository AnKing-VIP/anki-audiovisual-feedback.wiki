Welcome to the Audiovisual Feedback add-on's wiki!

## How to create or customize themes

Themes are stored under the `user_files/themes` subfolder of the add-on. You can access the folder from the add-on's config:

1. Go to the **AnKing** menu.

![image](https://github.com/AnKing-VIP/anki-audiovisual-feedback/assets/41397710/b69ef291-a153-4bf6-9051-9f3c5d35eece)


2. Click on **Audiovisual Feedback**

![image](https://github.com/AnKing-VIP/anki-audiovisual-feedback/assets/41397710/b06f5cd6-bf43-424d-89ff-8e1e031691d4)

3. Click on the **Open Theme Folder** button.

![image](https://github.com/AnKing-VIP/anki-audiovisual-feedback/assets/41397710/3aff657a-c6c5-4893-93b6-7712a7fd6b85)

This will take you to the chosen theme's files.
![image](https://github.com/AnKing-VIP/anki-audiovisual-feedback/assets/41397710/8f4baca2-3522-4dee-9b48-1507a6b4bdfc)


If you have images and sounds and want to make a new theme from them, you can simply copy an existing theme folder and replace the images and sounds. This should work, given that you preserve the folder structure described below. For more advanced customizations, you'll need some familiarity with JavaScript and CSS.

### The theme folder structure

#### The images subfolder

![image](https://github.com/AnKing-VIP/anki-audiovisual-feedback/assets/41397710/16888b10-fd47-4c7b-af24-564d041000ea)

The `images` subfolder contains further subfolders. Each subfolder stores images used for the review state described by the folder name.

Some themes don't have certain subfolders, and some don't have images at all (so no images folder).

#### The sounds subfolder

The `sounds` subfolder is structured exactly like the images subfolder, except of course that it stores sound files instead of images.

#### The web subfolder

![image](https://github.com/AnKing-VIP/anki-audiovisual-feedback/assets/41397710/834c0f8f-05da-4647-bf53-c2b3833c1d41)

The `web` subfolder contains the JavaScript logic and CSS styling of the theme. The default themes mostly use the same code.

The add-on knows about the following files in this folder: `reviewer.js`, `reviewer.css`, `congrats.js`, `congrats.css`. Any can be omitted if not needed for the theme.

The add-on expects `reviewer.js` to define the following global functions:

- `window.avfReviewStart()`: Called when review starts.
- `window.avfAnswer(ease)`: Called when you rate a card, where ease is the string `"again"|"hard"|"good"|"easy"`.
- `window.avfIntermission()`: Called when you repeatedly fail cards and need a break.

You're free to implement these functions as you like. The default themes handle image display there, while sound playback is actually done by the add-on's code.
