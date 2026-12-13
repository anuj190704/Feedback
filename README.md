# Feedback

A web-based feedback application built with **ASP.NET Web Forms (C#)**. Users can answer feedback questions through simple web pages, and the responses can be stored and reviewed.

## Features

- Feedback form with questions (`question.aspx`)
- Server-side handling written in C# (code-behind files)
- Easy to extend with new questions and pages
- [Add more features here, e.g. admin login, results page, database storage]

## Tech Stack

| Layer     | Technology                           |
|-----------|--------------------------------------|
| Frontend  | ASP.NET Web Forms (.aspx), HTML, CSS |
| Backend   | C#, .NET Framework                   |
| Database  | [SQL Server / MS Access, edit this]  |
| IDE       | Visual Studio                        |

## Project Structure

```
Feedback/
├── question.aspx        # Question page (markup)
├── question.aspx.cs     # Question page (C# code-behind)
├── Web.config           # App configuration and connection strings
├── App_Data/            # Database files (if any)
└── ...                  # Other pages, images, and styles
```

## Getting Started

### Prerequisites

- Windows PC
- [Visual Studio](https://visualstudio.microsoft.com/) with the **ASP.NET and web development** workload
- .NET Framework (version used by this project)
- [SQL Server / database used, edit this]

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/anuj190704/Feedback.git
   ```
2. Open the project folder in Visual Studio (**File → Open → Web Site**, then select the `Feedback` folder).
3. Update the database connection string in `Web.config` to match your machine.
4. Press **F5** (or click **Run**) to start the site in your browser.

## Usage

1. Open the site in your browser.
2. Go to the question page and fill in the feedback form.
3. Submit your answers.
4. [Describe how feedback is viewed or stored, edit this]

## Contributing

1. Fork the repository
2. Create a new branch: `git checkout -b feature-name`
3. Commit your changes: `git commit -m "Add feature"`
4. Push the branch: `git push origin feature-name`
5. Open a Pull Request

## Author

**Anuj Kumar**
GitHub: [@anuj190704](https://github.com/anuj190704)

## License

This project is open source. [Add a license, e.g. MIT, if you want others to reuse it.]
