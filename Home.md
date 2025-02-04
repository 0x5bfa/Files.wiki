## Preface

We're explaining how we constructed architecture, so new contributors can easily participate in our community.

## Basic architecture

Excluding `Sidebar`, all controls of them below are `UserControl`s to pass arbitrary DP. While associated `FolderBrowser` is created when a tab created and that tab has its `FolderBrowser` instance, other controls, such as `InfoPane` and `Toolbar` in `Sidebar.Content` are single-instantiated and receive the current focused `FolderBrowser`

![MainPage XAML Structure](https://github.com/user-attachments/assets/f0a96d6f-32d2-4183-a3aa-e41e0f782351)
