Here, we will list the coding styles to be used in Alcoholic.

## Naming Conventions

- A folder and sub folder name should always start with small letters and the files belongs the folders is always in pascal case.

## Structuring Folder

- All the components except global components should be written inside the components folder.

- The style is managed by the corresponding component.

- The image must be located under the assets folder.

## Ordering imports in the file

- Divide all imports into segments logically and provide one line gap between each segment as it helps during code review.

  1. Direct React or React Native Import

  2. Import libraries or components in project (all sorted alphabetically)

  3. Import external libraries (all sorted alphabetically)

- Ensure you should order all the imports added in the component/screen file alphabetically and sequentially in the below order.

## Remove logs

- Remove all the `console.log()` statements as too many log statements may impact the performance of the app.

## Commenting Conventions

- Place the comment on a separate line, not at the end of a line of code.

- Begin comment text with an uppercase letter.

- End comment text with a period.

- Attach comments to code only where necessary. This is not only in keeping with React best practices, it also serves two purposes at the same time:

  1. It’ll keep code visually clutter free.

  2. You’ll avoid a potential conflict between comment and code, if you happen to alter the code at some later point in time.

## Do use Safe Area View

- If you want your app to look good on every device you should use SafeAreaView which provides automatic padding when a view intersects with a safe area (notch, status bar, home indicator).

## Add Loading spinners While Fetching The Data Or Waiting For an API Response

- This is something that is very easy to implement. Adding Loading Indicators makes your app look more responsive and professional to users.