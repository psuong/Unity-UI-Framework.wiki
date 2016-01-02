# API

## UIManager Public Methods
| Method Name | Method Description |
|-------------|--------------------|
|`void OpenScreen(string name)` | Default method for Unity's UI to catch. Activates an instance of a UIScreen and deactivates every other instances of UIScreen.|
|`void CloseAllScreens() `| Deactivates all instances of UIScreens. |

## UIScreen Protected Variables
| Variable Name | Variable Description |
|---------------|----------------------|
| `Dictionary<string, Text> textDict` | Stores all references to objects of type Text using a string Key from the Hierarchy|
| `Dictionary<string, Image> imageDict` | Stores all references to objects of type Image using a string Key from the Hierarchy|
| `Dictionary<string, Slider> sliderDict` | Stores all references to objects of type Slider using a string Key from the Hierarchy|

## UIScreen Public Methods
| Method Name | Method Description |
|-------------|--------------------|
| `void SetUp()` | Populates `textDict`, `imageDict`, and  `sliderDict` dictionaries with references to all components of type `Text`, `Image`, and `Slider` from the Hierarchy.
| `void OpenThisScreen()` | Activates the instance of a gameObject that `UIScreen` is attached to.|
| `void CloseThisScreen()` | Deactivates the instance of a gameObject that `UIScreen` is attached to.|
| `void SetImageFill(string imageName, float fillValue)` | Sets the image's fill amount to a specified value. |
| `void SetImageColor(string imageName, float r, float g, float b, float b, float a = 1)` | Sets an Image's color component to a color value based on RGBA values.|
| `void SetImageColor(string imageName, Color color)` | Sets an Image's color component to one of Unity's `Color.<color name>` color.|
| `void SetText(string textName, string screenText)` | Sets a Text component's display text to be a custom message. |
| `IEnumerator TextProgression(string textName, string rollingText, KeyCode interruptKey)` | Sets a Text component's display text to be a custom message that appears over time. |
| `void SetSliderFill(string sliderName, float sliderValue)` | Sets a Slider's `fillAmount` to be a desired amount. |
| `void SetSliderFill(string sliderName, int sliderValue)` | Sets a Slider's `fillAmount` to be a desired amount. |
| `Image GetImage(string imageName)` | Returns an instance of an image. |
| `Slider GetSlider(string sliderName)` | Returns an instance of a slider. |
| `Text GetText(string textName)` | Returns an instance of a text. |

