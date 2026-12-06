<div align="center">

# 🎬 Movies Scope

**A sleek, modern, and intuitive movie discovery mobile application built with Flutter and a dark-mode aesthetic.**

[![GitHub Repo](https://img.shields.io/badge/GitHub-Movies--Scope-181717?style=for-the-badge&logo=github)](https://github.com/abd-alghani-soud/Movies-Scope)
[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev/)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev/)
[![API](https://img.shields.io/badge/API-TMDB-01B4E4?style=for-the-badge&logo=themoviedatabase&logoColor=white)](https://www.themoviedb.org/)

</div>

---

## 📖 Overview

**Movies Scope** is a feature-rich cross-platform mobile application built with **Flutter** for movie enthusiasts to effortlessly explore trending films, search through an extensive catalog, view comprehensive movie details, and curate their own personal watchlist. Designed with a focus on clean UI/UX and smooth navigation, the app delivers an immersive dark-themed browsing experience.

---

## ✨ Key Features

* **🏠 Dynamic Home Feed:**
    * **Play Now Carousel:** Interactive featured movie slider with pagination indicators for currently screening titles.
    * **Most Popular Section:** Quick-access grid displaying top-rated and trending films along with their star ratings.
    * **"See All" Expansion:** Dedicated views to browse full lists of categorized movies.
* **🔍 Real-Time Instant Search:**
    * Fast, responsive search bar with live query updates and loading state indicators.
    * Clean result cards featuring movie posters, titles, and exact release dates.
* **📄 Detailed Movie Insights:**
    * Immersive backdrop blur effect paired with high-resolution poster art.
    * Displays release year, precise user rating scores, and a dedicated **Story Line** synopsis section.
* **❤️ Personal Favorites / Watchlist:**
    * One-tap favorite toggling directly from the movie details screen.
    * Dedicated **Your Favorites** tab to store and manage saved movies locally for quick access.
* **🧭 Seamless Bottom Navigation:**
    * Clean 3-tab navigation bar (`Home`, `Search`, `Favorites`) with active state highlighting.

---

## 📱 Screenshots

<div align="center">
  <table>
    <tr>
      <td align="center"><b>Home Screen</b></td>
      <td align="center"><b>Search (Loading)</b></td>
      <td align="center"><b>Search Results</b></td>
    </tr>
    <tr>
      <td><img src="screenshots/home.jpg" alt="Home Screen" width="240"/></td>
      <td><img src="screenshots/search_loading.jpg" alt="Search Loading" width="240"/></td>
      <td><img src="screenshots/search_results.jpg" alt="Search Results" width="240"/></td>
    </tr>
    <tr>
      <td align="center"><b>Favorites List</b></td>
      <td align="center"><b>Movie Details</b></td>
      <td></td>
    </tr>
    <tr>
      <td><img src="screenshots/favorites.jpg" alt="Favorites Screen" width="240"/></td>
      <td><img src="screenshots/details.jpg" alt="Movie Details" width="240"/></td>
      <td></td>
    </tr>
  </table>
</div>

---

## 🛠️ Tech Stack & Packages

* **Framework:** Flutter
* **Language:** Dart
* **Architecture:** Clean Architecture / Feature-based structure
* **State Management:** BLoC / Cubit
* **Networking:** Dio / HTTP (`TMDB REST API`)
* **Local Storage:** Hive / SharedPreferences (for offline Favorites persistence)
* **Image Caching:** `cached_network_image`

---

## 🚀 Getting Started

Follow these steps to run the project locally on your machine:

### Prerequisites

* [Flutter SDK](https://docs.flutter.dev/get-started/install) installed and configured
* Android Studio / VS Code with Flutter & Dart extensions
* A free API key from [TMDB (The Movie Database)](https://www.themoviedb.org/settings/api)

### Installation

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/abd-alghani-soud/Movies-Scope.git](https://github.com/abd-alghani-soud/Movies-Scope.git)
   cd Movies-Scope
   
### Install dependencies:

```bash
flutter pub get
```

### Run the application:

```bash
flutter run
```

### 👨‍💻 Author
**Abd Alghani Soud**  
GitHub: [@abd-alghani-soud](https://github.com/abd-alghani-soud)
