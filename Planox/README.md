# Planox
Planox is a calendar and scheduling web application built using ASP.NET Core 8 and SQL Server.
It provides secure authentication, role-based access, and user-specific event management through a clean and responsive interface.

# Overview
Planox allows users to manage events through an interactive calendar while maintaining secure access using ASP.NET Core Identity.
The application follows a modern MVC architecture and uses Entity Framework Core for database operations.

# Features
User authentication and authorization with ASP.NET Core Identity

Role-based access for admin and standard users

Interactive calendar with event creation, update, and deletion

Secure password hashing and email-based login

Responsive UI using Bootstrap and Tailwind CSS

# Tech Stack
ASP.NET Core 8 (MVC)

C#

Entity Framework Core

SQL Server

ASP.NET Core Identity

Razor Views

Bootstrap, Tailwind CSS

Backend:
# git clone https://github.com/Akshat-Srivastava2004/Planox.git
cd Planox
dotnet ef database update
dotnet run

Project Structure:
Planox/
├── Controllers
├── Models
├── Views
|---Areas
├── Data
├── Migrations
├── wwwroot
├── Program.cs
└── README.md

# Future Enhancements

1-External calendar integrations

2-Notifications and reminders

3-Drag-and-drop event management