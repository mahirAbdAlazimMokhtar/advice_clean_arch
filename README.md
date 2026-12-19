# Flutter advice app · BLoC and Cubit

A small app for comparing event-driven BLoC with method-driven Cubit on the same task: request a piece of advice and show the result or an error.

## Trace a request

1. Compare the [BLoC](lib/2_application/screens/advice/bloc/advice_bloc.dart) and [Cubit](lib/2_application/screens/advice/cubit/advicer_cubit.dart) implementations.
2. Follow the [use case](lib/1_domain/usecases/advice_usecases.dart) to the [repository contract](lib/1_domain/repositories/advice_repo.dart).
3. The [repository implementation](lib/0_data/repositories/advice_repo_impl.dart) calls the [remote data source](lib/0_data/datasources/remote_datasource/advice_remote_datasource.dart). It returns an `Either<Failure, AdviceEntity>`, mapping server exceptions to `ServerFailure` and unexpected exceptions to `GeneralFailure`.
4. See [dependency registration](lib/di_injection.dart) for how the layers connect.

## Run locally

Use a Flutter SDK compatible with the Dart constraint in [pubspec.yaml](pubspec.yaml). For the app, start an emulator or connect a device.

```sh
git clone https://github.com/mahirAbdAlazimMokhtar/advice_clean_arch.git
cd advice_clean_arch
flutter pub get
flutter run
```

The live request needs network access. To compare the two screens, start with the [BLoC screen](lib/2_application/screens/advice/bloc_advic_screen.dart) and the [Cubit screen](lib/2_application/screens/advice/cubit_advice_screen.dart).
