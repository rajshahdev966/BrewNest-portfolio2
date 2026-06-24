# Brewnest ☕️ — Premium Café Experience & Workspace Portal

Brewnest is a mobile-first, high-converting web application designed for artisanal cafés. Built with a focus on high-performance **Vanilla JavaScript** and a **Zero-Overhead Serverless Backend**, it bridges the gap between luxury aesthetic design and practical business utility.

## 🚀 Live Demo
**[Experience Brewnest Live](https://rajshahdev966.github.io/Brewnest-portfolio2/)**

---

## ✨ Key Features

* **Cinematic Video Experience:** Immersive hero sections designed for high customer conversion.
* **Live Café Status System:** Real-time indicator displaying current dynamic store capacity and operating hours.
* **Workspace Reservation System:** Direct table and remote workspace booking functionality.
* **Zero-Overhead Serverless Backend:** Form captures bypass heavy server infrastructure and route directly to the owner's private Google Sheet via Google Apps Script.
* **Premium Glassmorphism UI:** Modern, translucent interface layering optimized for readability.
* **Interactive Menu & Specialty E-Commerce:** Filterable specialty coffee selections with visual state previews.

---

## 🛠️ Tech Stack

* **Frontend:** HTML5, CSS3 (CSS Grid/Flexbox), High-Performance Vanilla JavaScript
* **Backend Data Capture:** Google Apps Script, Google Sheets API
* **Design System:** Custom Glassmorphic UI, Mobile-First Responsive Grid

---

## 📐 Architecture: The Serverless Data Flow

To eliminate cloud server hosting costs (e.g., AWS/Node.js) while maintaining seamless operations for the café staff, Brewnest utilizes an asynchronous, event-driven capture flow:
[ Client Browser Form (Vanilla JS) ]
│
│ (Async POST Request)
▼
[ Google Apps Script Web App ]
│
│ (Appends sanitized row)
▼
[ Manager's Live Google Sheet ] ──► Automatically triggers staff view

---
