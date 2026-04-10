App Starts → MainApp.java (JavaFX launch)
           → loads main.fxml (Dashboard)
           → LoadingTask (background thread) reads rooms.dat, customers.dat, bookings.dat
           → User navigates to Room / Customer / Booking / Billing screens
           → Every CRUD action saves to .dat file via FileHandler
           → On exit, all data is persisted
