# Directconnect
Na
import 'package:flutter/material.dart';
import 'package:firebase_core/firebase_core.dart'; // Import this
import 'firebase_options.dart'; // Import the file generated in Step 3

void main() async { // Note the 'async'
  WidgetsFlutterBinding.ensureInitialized(); // Required
  await Firebase.initializeApp(
    options: DefaultFirebaseOptions.currentPlatform,
  );
  runApp(const DirectConnectApp());
}
