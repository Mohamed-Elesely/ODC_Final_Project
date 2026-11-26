# ODC Final Project: Shopping App

Android shopping app written in Java. It was my final project for the ODC training program. Products come from the public Fake Store API.

## Features
- Onboarding, sign up, sign in and verification screens
- Home screen with an image slideshow
- Product lists by category: electronics, jewelery, men's clothing, women's clothing
- Product details, search and filters
- Favorites
- Cart, checkout and order confirmation
- Account screen

## Tech stack
- Java, Android SDK
- MVVM (ViewModel, Repository)
- Retrofit with Gson for the API calls
- Glide for images
- ImageSlideshow library

## Project structure
```
app/src/main/java/com/example/fnal/
  view/        screens (activities)
  Adapter/     RecyclerView adapters
  model/       data models
  network/     API interface and Retrofit instance
  repository/  data access
  viewmodel/   ViewModels
```

## Run it
1. Clone the repository.
2. Open it in Android Studio and let Gradle sync.
3. Run the `app` configuration on an emulator or a device.

## Author
Mohamed Elesely, QA Engineer. [LinkedIn](https://www.linkedin.com/in/mohamed-elesely-42b24621b)
