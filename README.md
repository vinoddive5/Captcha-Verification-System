# 🔐 CaptchaVerify – ASP.NET MVC

![ASP.NET](https://img.shields.io/badge/ASP.NET-MVC-5C2DE0?logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-.NET_Framework-228B22)
![CAPTCHA](https://img.shields.io/badge/CAPTCHA-CaptchaMvc-E67E22)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3.3-7952B3?logo=bootstrap&logoColor=white)
![IDE](https://img.shields.io/badge/IDE-Visual_Studio-6B3FA0)

A simple CAPTCHA verification web application built with **ASP.NET MVC** and **C#**. It checks whether a visitor is human before showing the success page, which helps protect websites from spam and automated bots.

## 📸 Screenshots

### CAPTCHA Page
![CAPTCHA page](screenshots%20and%20video/Screenshot%201.png)

### Success Page
![Success page](screenshots%20and%20video/Screenshot%202.png)

## 🎥 Demo Video

[PASTE_VIDEO_LINK_HERE](https://github.com/vinoddive5/Captcha-Verification-System/blob/main/screenshots%20and%20video/CaptchaVerifyProject.mp4)

## ✨ Features

- CAPTCHA image with 5 characters
- Server-side CAPTCHA validation
- Error message when the CAPTCHA is wrong
- Success page after correct verification
- Refresh button to load a new CAPTCHA
- Responsive design using Bootstrap 5
- Header, About section and footer

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| ASP.NET MVC (.NET Framework) | Web framework |
| C# | Backend logic |
| Razor | View engine |
| CaptchaMvc.Mvc5 (NuGet package) | CAPTCHA generation and validation |
| Bootstrap 5.3.3 | Styling and layout |
| Bootstrap Icons | Icons |
| JavaScript | Input placeholder and refresh |

## 📂 Project Structure

```
Captcha_Verification/
├── Controllers/
│   └── HomeController.cs
├── Views/
│   └── Home/
│       ├── Index.cshtml
│       └── Success.cshtml
└── Web.config
```

## 🚀 Getting Started

### Prerequisites

- Visual Studio with the **ASP.NET and web development** workload
- .NET Framework

### Installation

1. Clone the repository (replace `<repository-name>` with your repository's name):

   ```bash
   git clone https://github.com/vinoddive5/<repository-name>.git
   ```

2. Open the solution file (`.sln`) in Visual Studio.

3. Restore the NuGet packages. This project uses the **CaptchaMvc.Mvc5** package. If it is missing, run this in the Package Manager Console:

   ```powershell
   Install-Package CaptchaMvc.Mvc5
   ```

4. Press **F5** to run the project.

## ⚙️ How It Works

1. The `Index` page displays a CAPTCHA using `@Html.Captcha(5)`.
2. The user enters the text and clicks **Verify CAPTCHA**.
3. The `HomeController` validates the input using `this.IsCaptchaValid()`.
4. If it is correct, the user is redirected to the `Success` page.
5. If it is wrong, an error message is shown on the same page.

## 👨‍💻 Author

**Vinod Dive**
GitHub: [@vinoddive5](https://github.com/vinoddive5)

⭐ If you like this project, give it a star!
