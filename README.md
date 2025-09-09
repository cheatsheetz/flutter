# Flutter Cheat Sheet

## Quick Reference

Flutter is Google's UI toolkit for building natively compiled applications for mobile, web, and desktop from a single codebase using Dart.

### Setup and Installation

```bash
# Download Flutter SDK from https://flutter.dev/docs/get-started/install

# Add Flutter to PATH
export PATH="$PATH:`pwd`/flutter/bin"

# Verify installation
flutter doctor

# Create new project
flutter create my_app
cd my_app

# Run app
flutter run

# Run on specific device
flutter devices
flutter run -d <device-id>

# Hot reload: Press 'r' in terminal
# Hot restart: Press 'R' in terminal
```

## Core Concepts and Architecture

### Dart Fundamentals

```dart
// Variables
var name = 'Flutter';
String title = 'Hello World';
int count = 0;
double price = 99.99;
bool isVisible = true;
List<String> items = ['item1', 'item2'];
Map<String, dynamic> data = {'key': 'value'};

// Functions
String greet(String name) {
  return 'Hello, $name';
}

// Arrow functions
String greet(String name) => 'Hello, $name';

// Optional parameters
void doSomething({String? name, int count = 0}) {
  // Implementation
}

// Classes
class Person {
  String name;
  int age;
  
  Person(this.name, this.age);
  
  Person.named({required this.name, required this.age});
  
  void introduce() {
    print('Hi, I\'m $name and I\'m $age years old');
  }
}

// Inheritance
class Student extends Person {
  String school;
  
  Student(String name, int age, this.school) : super(name, age);
  
  @override
  void introduce() {
    super.introduce();
    print('I study at $school');
  }
}
```

### Basic Widget Structure

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Flutter Demo',
      theme: ThemeData(
        primarySwatch: Colors.blue,
      ),
      home: HomeScreen(),
      debugShowCheckedModeBanner: false,
    );
  }
}

class HomeScreen extends StatefulWidget {
  @override
  _HomeScreenState createState() => _HomeScreenState();
}

class _HomeScreenState extends State<HomeScreen> {
  int _counter = 0;

  void _incrementCounter() {
    setState(() {
      _counter++;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Flutter Demo'),
      ),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: <Widget>[
            Text(
              'You have pushed the button this many times:',
            ),
            Text(
              '$_counter',
              style: Theme.of(context).textTheme.headline4,
            ),
          ],
        ),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: _incrementCounter,
        tooltip: 'Increment',
        child: Icon(Icons.add),
      ),
    );
  }
}
```

## Widgets

### Layout Widgets

```dart
// Container
Container(
  width: 200,
  height: 100,
  margin: EdgeInsets.all(16),
  padding: EdgeInsets.symmetric(horizontal: 20, vertical: 10),
  decoration: BoxDecoration(
    color: Colors.blue,
    borderRadius: BorderRadius.circular(10),
    boxShadow: [
      BoxShadow(
        color: Colors.grey.withOpacity(0.3),
        spreadRadius: 2,
        blurRadius: 5,
        offset: Offset(0, 3),
      ),
    ],
  ),
  child: Text('Hello Flutter'),
)

// Row (horizontal)
Row(
  mainAxisAlignment: MainAxisAlignment.spaceBetween,
  crossAxisAlignment: CrossAxisAlignment.center,
  children: [
    Text('Left'),
    Text('Center'),
    Text('Right'),
  ],
)

// Column (vertical)
Column(
  mainAxisAlignment: MainAxisAlignment.center,
  crossAxisAlignment: CrossAxisAlignment.start,
  children: [
    Text('Top'),
    Text('Middle'),
    Text('Bottom'),
  ],
)

// Stack (overlay)
Stack(
  children: [
    Container(
      width: 100,
      height: 100,
      color: Colors.red,
    ),
    Positioned(
      top: 20,
      left: 20,
      child: Text('Overlay'),
    ),
  ],
)

// Expanded (takes remaining space)
Row(
  children: [
    Expanded(
      flex: 2,
      child: Container(color: Colors.red, height: 100),
    ),
    Expanded(
      flex: 1,
      child: Container(color: Colors.blue, height: 100),
    ),
  ],
)

// Flexible (flexible space)
Row(
  children: [
    Flexible(
      child: Container(
        color: Colors.red,
        height: 100,
        child: Text('This can shrink'),
      ),
    ),
    Container(
      color: Colors.blue,
      height: 100,
      width: 50,
    ),
  ],
)
```

### Input Widgets

```dart
// TextField
TextField(
  controller: _textController,
  decoration: InputDecoration(
    labelText: 'Enter your name',
    hintText: 'John Doe',
    border: OutlineInputBorder(),
    prefixIcon: Icon(Icons.person),
    suffixIcon: IconButton(
      icon: Icon(Icons.clear),
      onPressed: () => _textController.clear(),
    ),
  ),
  keyboardType: TextInputType.text,
  obscureText: false,
  onChanged: (value) {
    print('Text changed: $value');
  },
  onSubmitted: (value) {
    print('Text submitted: $value');
  },
)

// Form with validation
Form(
  key: _formKey,
  child: Column(
    children: [
      TextFormField(
        validator: (value) {
          if (value == null || value.isEmpty) {
            return 'Please enter some text';
          }
          return null;
        },
        decoration: InputDecoration(labelText: 'Name'),
      ),
      ElevatedButton(
        onPressed: () {
          if (_formKey.currentState!.validate()) {
            ScaffoldMessenger.of(context).showSnackBar(
              SnackBar(content: Text('Processing Data')),
            );
          }
        },
        child: Text('Submit'),
      ),
    ],
  ),
)

// Checkbox
Checkbox(
  value: _isChecked,
  onChanged: (bool? value) {
    setState(() {
      _isChecked = value!;
    });
  },
)

// Radio Button
RadioListTile<String>(
  title: Text('Option 1'),
  value: 'option1',
  groupValue: _selectedOption,
  onChanged: (String? value) {
    setState(() {
      _selectedOption = value!;
    });
  },
)

// Switch
Switch(
  value: _isSwitched,
  onChanged: (bool value) {
    setState(() {
      _isSwitched = value;
    });
  },
)

// Slider
Slider(
  value: _currentSliderValue,
  min: 0,
  max: 100,
  divisions: 5,
  label: _currentSliderValue.round().toString(),
  onChanged: (double value) {
    setState(() {
      _currentSliderValue = value;
    });
  },
)
```

### Display Widgets

```dart
// Text
Text(
  'Hello Flutter',
  style: TextStyle(
    fontSize: 24,
    fontWeight: FontWeight.bold,
    color: Colors.blue,
    decoration: TextDecoration.underline,
    fontFamily: 'Roboto',
  ),
  textAlign: TextAlign.center,
  overflow: TextOverflow.ellipsis,
  maxLines: 2,
)

// RichText
RichText(
  text: TextSpan(
    text: 'Hello ',
    style: DefaultTextStyle.of(context).style,
    children: <TextSpan>[
      TextSpan(
        text: 'bold',
        style: TextStyle(fontWeight: FontWeight.bold),
      ),
      TextSpan(text: ' world!'),
    ],
  ),
)

// Image
Image.asset(
  'assets/images/logo.png',
  width: 200,
  height: 100,
  fit: BoxFit.cover,
)

Image.network(
  'https://example.com/image.jpg',
  loadingBuilder: (context, child, loadingProgress) {
    if (loadingProgress == null) return child;
    return CircularProgressIndicator(
      value: loadingProgress.expectedTotalBytes != null
          ? loadingProgress.cumulativeBytesLoaded /
              loadingProgress.expectedTotalBytes!
          : null,
    );
  },
  errorBuilder: (context, error, stackTrace) {
    return Text('Failed to load image');
  },
)

// Icon
Icon(
  Icons.favorite,
  color: Colors.red,
  size: 24.0,
)

// CircleAvatar
CircleAvatar(
  radius: 30,
  backgroundImage: NetworkImage('https://example.com/avatar.jpg'),
  backgroundColor: Colors.grey,
)

// Card
Card(
  elevation: 5,
  child: Padding(
    padding: EdgeInsets.all(16),
    child: Column(
      children: [
        Text('Card Title'),
        Text('Card content goes here'),
      ],
    ),
  ),
)
```

### List Widgets

```dart
// ListView
ListView(
  children: [
    ListTile(
      leading: Icon(Icons.person),
      title: Text('John Doe'),
      subtitle: Text('Software Developer'),
      trailing: Icon(Icons.arrow_forward_ios),
      onTap: () {
        print('Tapped John Doe');
      },
    ),
    ListTile(
      leading: Icon(Icons.person),
      title: Text('Jane Smith'),
      subtitle: Text('Designer'),
      trailing: Icon(Icons.arrow_forward_ios),
    ),
  ],
)

// ListView.builder (efficient for large lists)
ListView.builder(
  itemCount: items.length,
  itemBuilder: (context, index) {
    return ListTile(
      title: Text(items[index].title),
      subtitle: Text(items[index].subtitle),
      onTap: () {
        // Handle tap
      },
    );
  },
)

// GridView
GridView.count(
  crossAxisCount: 2,
  crossAxisSpacing: 10,
  mainAxisSpacing: 10,
  children: List.generate(20, (index) {
    return Card(
      child: Center(
        child: Text('Item $index'),
      ),
    );
  }),
)

// GridView.builder
GridView.builder(
  gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(
    crossAxisCount: 2,
    crossAxisSpacing: 10,
    mainAxisSpacing: 10,
  ),
  itemCount: items.length,
  itemBuilder: (context, index) {
    return Card(
      child: Column(
        children: [
          Image.network(items[index].imageUrl),
          Text(items[index].title),
        ],
      ),
    );
  },
)
```

## State Management

### setState (Built-in)

```dart
class CounterWidget extends StatefulWidget {
  @override
  _CounterWidgetState createState() => _CounterWidgetState();
}

class _CounterWidgetState extends State<CounterWidget> {
  int _counter = 0;

  void _increment() {
    setState(() {
      _counter++;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Text('Count: $_counter'),
        ElevatedButton(
          onPressed: _increment,
          child: Text('Increment'),
        ),
      ],
    );
  }
}
```

### Provider

```yaml
# pubspec.yaml
dependencies:
  provider: ^6.0.3
```

```dart
// Model
class Counter with ChangeNotifier {
  int _count = 0;
  
  int get count => _count;
  
  void increment() {
    _count++;
    notifyListeners();
  }
  
  void decrement() {
    _count--;
    notifyListeners();
  }
}

// Main app setup
void main() {
  runApp(
    ChangeNotifierProvider(
      create: (context) => Counter(),
      child: MyApp(),
    ),
  );
}

// Consumer widget
class CounterWidget extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Consumer<Counter>(
      builder: (context, counter, child) {
        return Column(
          children: [
            Text('Count: ${counter.count}'),
            ElevatedButton(
              onPressed: () => counter.increment(),
              child: Text('Increment'),
            ),
          ],
        );
      },
    );
  }
}

// Using Provider.of
class AnotherWidget extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    final counter = Provider.of<Counter>(context);
    return Text('Count: ${counter.count}');
  }
}
```

### Riverpod

```yaml
dependencies:
  flutter_riverpod: ^2.3.6
```

```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';

// Provider
final counterProvider = StateNotifierProvider<Counter, int>((ref) {
  return Counter();
});

class Counter extends StateNotifier<int> {
  Counter() : super(0);

  void increment() => state++;
  void decrement() => state--;
}

// Main app
void main() {
  runApp(
    ProviderScope(
      child: MyApp(),
    ),
  );
}

// Consumer widget
class CounterWidget extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final count = ref.watch(counterProvider);
    
    return Column(
      children: [
        Text('Count: $count'),
        ElevatedButton(
          onPressed: () => ref.read(counterProvider.notifier).increment(),
          child: Text('Increment'),
        ),
      ],
    );
  }
}
```

### Bloc Pattern

```yaml
dependencies:
  flutter_bloc: ^8.1.3
```

```dart
// Events
abstract class CounterEvent {}

class CounterIncrement extends CounterEvent {}
class CounterDecrement extends CounterEvent {}

// State
class CounterState {
  final int count;
  
  CounterState(this.count);
}

// Bloc
class CounterBloc extends Bloc<CounterEvent, CounterState> {
  CounterBloc() : super(CounterState(0)) {
    on<CounterIncrement>((event, emit) {
      emit(CounterState(state.count + 1));
    });
    
    on<CounterDecrement>((event, emit) {
      emit(CounterState(state.count - 1));
    });
  }
}

// Widget
class CounterWidget extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return BlocProvider(
      create: (context) => CounterBloc(),
      child: BlocBuilder<CounterBloc, CounterState>(
        builder: (context, state) {
          return Column(
            children: [
              Text('Count: ${state.count}'),
              ElevatedButton(
                onPressed: () => context.read<CounterBloc>().add(CounterIncrement()),
                child: Text('Increment'),
              ),
            ],
          );
        },
      ),
    );
  }
}
```

## Navigation

### Basic Navigation

```dart
// Navigate to new screen
Navigator.push(
  context,
  MaterialPageRoute(builder: (context) => SecondScreen()),
);

// Navigate with data
Navigator.push(
  context,
  MaterialPageRoute(
    builder: (context) => DetailScreen(data: myData),
  ),
);

// Pop (go back)
Navigator.pop(context);

// Pop with result
Navigator.pop(context, 'result data');

// Replace current screen
Navigator.pushReplacement(
  context,
  MaterialPageRoute(builder: (context) => NewScreen()),
);

// Remove all previous screens
Navigator.pushAndRemoveUntil(
  context,
  MaterialPageRoute(builder: (context) => HomeScreen()),
  (Route<dynamic> route) => false,
);
```

### Named Routes

```dart
// Main app
MaterialApp(
  initialRoute: '/',
  routes: {
    '/': (context) => HomeScreen(),
    '/second': (context) => SecondScreen(),
    '/detail': (context) => DetailScreen(),
  },
)

// Navigate using named routes
Navigator.pushNamed(context, '/second');

// Navigate with arguments
Navigator.pushNamed(
  context,
  '/detail',
  arguments: {'id': 123, 'title': 'Detail'},
);

// Retrieve arguments
class DetailScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    final Map<String, dynamic> args = 
        ModalRoute.of(context)!.settings.arguments as Map<String, dynamic>;
    
    return Scaffold(
      appBar: AppBar(title: Text(args['title'])),
      body: Text('ID: ${args['id']}'),
    );
  }
}
```

### Route Generation

```dart
class RouteGenerator {
  static Route<dynamic> generateRoute(RouteSettings settings) {
    final args = settings.arguments;

    switch (settings.name) {
      case '/':
        return MaterialPageRoute(builder: (_) => HomeScreen());
      case '/second':
        return MaterialPageRoute(builder: (_) => SecondScreen());
      case '/detail':
        if (args is Map<String, dynamic>) {
          return MaterialPageRoute(
            builder: (_) => DetailScreen(
              id: args['id'],
              title: args['title'],
            ),
          );
        }
        return _errorRoute();
      default:
        return _errorRoute();
    }
  }

  static Route<dynamic> _errorRoute() {
    return MaterialPageRoute(
      builder: (_) => Scaffold(
        appBar: AppBar(title: Text('Error')),
        body: Center(child: Text('ERROR: Route not found!')),
      ),
    );
  }
}

// Use in MaterialApp
MaterialApp(
  initialRoute: '/',
  onGenerateRoute: RouteGenerator.generateRoute,
)
```

## Platform Channels

### Method Channel

```dart
// Dart side
import 'package:flutter/services.dart';

class PlatformService {
  static const platform = MethodChannel('com.example.app/platform');

  static Future<String> getPlatformVersion() async {
    try {
      final String version = await platform.invokeMethod('getPlatformVersion');
      return version;
    } on PlatformException catch (e) {
      return "Failed to get platform version: '${e.message}'.";
    }
  }

  static Future<void> showToast(String message) async {
    try {
      await platform.invokeMethod('showToast', {'message': message});
    } on PlatformException catch (e) {
      print("Failed to show toast: '${e.message}'.");
    }
  }
}
```

```kotlin
// Android side (MainActivity.kt)
import io.flutter.embedding.android.FlutterActivity
import io.flutter.embedding.engine.FlutterEngine
import io.flutter.plugin.common.MethodChannel
import android.widget.Toast

class MainActivity: FlutterActivity() {
    private val CHANNEL = "com.example.app/platform"

    override fun configureFlutterEngine(flutterEngine: FlutterEngine) {
        super.configureFlutterEngine(flutterEngine)
        MethodChannel(flutterEngine.dartExecutor.binaryMessenger, CHANNEL).setMethodCallHandler { call, result ->
            when (call.method) {
                "getPlatformVersion" -> {
                    result.success(android.os.Build.VERSION.RELEASE)
                }
                "showToast" -> {
                    val message = call.argument<String>("message")
                    Toast.makeText(this, message, Toast.LENGTH_SHORT).show()
                    result.success(null)
                }
                else -> {
                    result.notImplemented()
                }
            }
        }
    }
}
```

```swift
// iOS side (AppDelegate.swift)
import UIKit
import Flutter

@UIApplicationMain
@objc class AppDelegate: FlutterAppDelegate {
  override func application(
    _ application: UIApplication,
    didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
  ) -> Bool {
    
    let controller : FlutterViewController = window?.rootViewController as! FlutterViewController
    let platformChannel = FlutterMethodChannel(name: "com.example.app/platform",
                                              binaryMessenger: controller.binaryMessenger)
    platformChannel.setMethodCallHandler({
      (call: FlutterMethodCall, result: @escaping FlutterResult) -> Void in
      
      switch call.method {
      case "getPlatformVersion":
        result(UIDevice.current.systemVersion)
      case "showToast":
        if let args = call.arguments as? Dictionary<String, Any>,
           let message = args["message"] as? String {
          // Show alert or toast equivalent
          result(nil)
        } else {
          result(FlutterError(code: "INVALID_ARGUMENT", message: "Invalid arguments", details: nil))
        }
      default:
        result(FlutterMethodNotImplemented)
      }
    })
    
    GeneratedPluginRegistrant.register(with: self)
    return super.application(application, didFinishLaunchingWithOptions: launchOptions)
  }
}
```

### Event Channel

```dart
// Dart side
import 'package:flutter/services.dart';

class BatteryService {
  static const platform = EventChannel('com.example.app/battery');

  static Stream<int> get batteryLevel {
    return platform.receiveBroadcastStream().map<int>((dynamic event) => event);
  }
}

// Usage
StreamSubscription<int>? _batterySubscription;

void _startListening() {
  _batterySubscription = BatteryService.batteryLevel.listen(
    (int batteryLevel) {
      setState(() {
        _batteryLevel = batteryLevel;
      });
    },
    onError: (error) {
      print('Battery level error: $error');
    },
  );
}

void _stopListening() {
  _batterySubscription?.cancel();
  _batterySubscription = null;
}
```

## Testing

### Unit Tests

```dart
// test/counter_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:myapp/counter.dart';

void main() {
  group('Counter', () {
    test('value should start at 0', () {
      expect(Counter().value, 0);
    });

    test('value should be incremented', () {
      final counter = Counter();
      counter.increment();
      expect(counter.value, 1);
    });

    test('value should be decremented', () {
      final counter = Counter();
      counter.decrement();
      expect(counter.value, -1);
    });
  });
}
```

### Widget Tests

```dart
// test/widget_test.dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:myapp/main.dart';

void main() {
  testWidgets('Counter increments smoke test', (WidgetTester tester) async {
    // Build our app and trigger a frame.
    await tester.pumpWidget(MyApp());

    // Verify that our counter starts at 0.
    expect(find.text('0'), findsOneWidget);
    expect(find.text('1'), findsNothing);

    // Tap the '+' icon and trigger a frame.
    await tester.tap(find.byIcon(Icons.add));
    await tester.pump();

    // Verify that our counter has incremented.
    expect(find.text('0'), findsNothing);
    expect(find.text('1'), findsOneWidget);
  });

  testWidgets('TextField input test', (WidgetTester tester) async {
    await tester.pumpWidget(MaterialApp(home: MyForm()));

    // Find the text field
    final textField = find.byType(TextField);

    // Enter text
    await tester.enterText(textField, 'Hello Flutter');
    await tester.pump();

    // Verify text was entered
    expect(find.text('Hello Flutter'), findsOneWidget);
  });
}
```

### Integration Tests

```dart
// integration_test/app_test.dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:integration_test/integration_test.dart';
import 'package:myapp/main.dart' as app;

void main() {
  IntegrationTestWidgetsFlutterBinding.ensureInitialized();

  group('end-to-end test', () {
    testWidgets('tap on the floating action button, verify counter',
        (tester) async {
      app.main();
      await tester.pumpAndSettle();

      // Verify the counter starts at 0.
      expect(find.text('0'), findsOneWidget);

      // Finds the floating action button to tap on.
      final Finder fab = find.byTooltip('Increment');

      // Emulate a tap on the floating action button.
      await tester.tap(fab);

      // Trigger a frame.
      await tester.pumpAndSettle();

      // Verify the counter increments by 1.
      expect(find.text('1'), findsOneWidget);
    });
  });
}
```

## Performance Optimization

### Widget Performance

```dart
// Use const constructors
class MyWidget extends StatelessWidget {
  const MyWidget({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return const Text('Static text');
  }
}

// Avoid rebuilding expensive widgets
class ExpensiveWidget extends StatefulWidget {
  final String title;
  final VoidCallback onTap;

  const ExpensiveWidget({
    Key? key,
    required this.title,
    required this.onTap,
  }) : super(key: key);

  @override
  _ExpensiveWidgetState createState() => _ExpensiveWidgetState();
}

class _ExpensiveWidgetState extends State<ExpensiveWidget> {
  @override
  Widget build(BuildContext context) {
    return ExpensiveChild(
      title: widget.title,
      onTap: widget.onTap,
    );
  }
}

// Use ListView.builder for large lists
ListView.builder(
  itemCount: items.length,
  itemBuilder: (context, index) {
    return ListTile(
      title: Text(items[index].title),
    );
  },
)

// Use RepaintBoundary for complex widgets
RepaintBoundary(
  child: ComplexAnimatedWidget(),
)

// Use AutomaticKeepAliveClientMixin to keep state
class MyPage extends StatefulWidget {
  @override
  _MyPageState createState() => _MyPageState();
}

class _MyPageState extends State<MyPage> 
    with AutomaticKeepAliveClientMixin {
  
  @override
  bool get wantKeepAlive => true;

  @override
  Widget build(BuildContext context) {
    super.build(context); // Must call super.build
    return Container(
      child: Text('This page will keep its state'),
    );
  }
}
```

### Build Method Optimization

```dart
class OptimizedWidget extends StatefulWidget {
  @override
  _OptimizedWidgetState createState() => _OptimizedWidgetState();
}

class _OptimizedWidgetState extends State<OptimizedWidget> {
  String _text = '';

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        // Extract static widgets
        const _StaticHeader(),
        
        // Only rebuild when needed
        Builder(
          builder: (context) {
            return Text(_text);
          },
        ),
        
        // Use const constructors
        const Divider(),
        
        // Extract complex widgets to separate methods or classes
        _buildComplexSection(),
      ],
    );
  }

  Widget _buildComplexSection() {
    return Container(
      // Complex widget structure
    );
  }
}

class _StaticHeader extends StatelessWidget {
  const _StaticHeader();

  @override
  Widget build(BuildContext context) {
    return AppBar(
      title: const Text('Static Header'),
    );
  }
}
```

## Popular Packages

### Essential Packages

```yaml
dependencies:
  # HTTP client
  http: ^0.13.5
  dio: ^5.3.2

  # State management
  provider: ^6.0.5
  flutter_riverpod: ^2.3.6
  flutter_bloc: ^8.1.3

  # Navigation
  go_router: ^10.1.2

  # Local storage
  shared_preferences: ^2.2.0
  hive: ^2.2.3
  sqflite: ^2.3.0

  # JSON serialization
  json_annotation: ^4.8.1

  # Image handling
  cached_network_image: ^3.2.3
  image_picker: ^1.0.2

  # UI components
  flutter_spinkit: ^5.2.0
  shimmer: ^3.0.0

  # Utils
  intl: ^0.18.1
  url_launcher: ^6.1.12
  package_info_plus: ^4.0.2
  device_info_plus: ^9.1.0

dev_dependencies:
  # Code generation
  build_runner: ^2.4.6
  json_serializable: ^6.7.1

  # Testing
  mockito: ^5.4.2
  integration_test:
    sdk: flutter
```

### Networking

```dart
// HTTP package
import 'package:http/http.dart' as http;
import 'dart:convert';

Future<Map<String, dynamic>> fetchUser(int userId) async {
  final response = await http.get(
    Uri.parse('https://jsonplaceholder.typicode.com/users/$userId'),
    headers: {'Content-Type': 'application/json'},
  );

  if (response.statusCode == 200) {
    return json.decode(response.body);
  } else {
    throw Exception('Failed to load user');
  }
}

// Dio package (more features)
import 'package:dio/dio.dart';

class ApiService {
  final Dio _dio = Dio();

  ApiService() {
    _dio.options.baseUrl = 'https://api.example.com';
    _dio.options.connectTimeout = const Duration(seconds: 5);
    _dio.options.receiveTimeout = const Duration(seconds: 3);
    
    // Add interceptors
    _dio.interceptors.add(LogInterceptor(responseBody: true));
    _dio.interceptors.add(
      InterceptorsWrapper(
        onRequest: (options, handler) {
          options.headers['Authorization'] = 'Bearer $token';
          handler.next(options);
        },
        onError: (error, handler) {
          // Handle errors globally
          handler.next(error);
        },
      ),
    );
  }

  Future<Response> get(String path) async {
    try {
      final response = await _dio.get(path);
      return response;
    } catch (e) {
      rethrow;
    }
  }

  Future<Response> post(String path, Map<String, dynamic> data) async {
    try {
      final response = await _dio.post(path, data: data);
      return response;
    } catch (e) {
      rethrow;
    }
  }
}
```

## Deployment and Distribution

### Android Deployment

```bash
# Build APK
flutter build apk

# Build App Bundle (recommended for Play Store)
flutter build appbundle

# Build for different architectures
flutter build apk --target-platform android-arm,android-arm64,android-x64 --split-per-abi
```

### iOS Deployment

```bash
# Build for iOS
flutter build ios

# Build for release
flutter build ios --release

# Create IPA
flutter build ipa
```

### App Signing

**Android (android/app/build.gradle):**

```gradle
android {
    signingConfigs {
        release {
            keyAlias keystoreProperties['keyAlias']
            keyPassword keystoreProperties['keyPassword']
            storeFile keystoreProperties['storeFile'] ? file(keystoreProperties['storeFile']) : null
            storePassword keystoreProperties['storePassword']
        }
    }
    buildTypes {
        release {
            signingConfig signingConfigs.release
        }
    }
}
```

**iOS:** Use Xcode to configure signing certificates and provisioning profiles.

### Build Configuration

```dart
// Different configurations for different environments
class Config {
  static const String apiUrl = String.fromEnvironment(
    'API_URL',
    defaultValue: 'https://api.staging.com',
  );
  
  static const bool isDebug = bool.fromEnvironment('DEBUG', defaultValue: false);
}

// Build with environment variables
// flutter build apk --dart-define=API_URL=https://api.production.com --dart-define=DEBUG=false
```

## Debugging

### Debug Tools

```dart
// Debug print
debugPrint('Debug message');

// Assert
assert(condition, 'Error message');

// Debug information
import 'package:flutter/foundation.dart';

if (kDebugMode) {
  print('Debug mode');
}

// Inspector
import 'package:flutter/rendering.dart';

void main() {
  debugPaintSizeEnabled = true; // Show widget boundaries
  runApp(MyApp());
}
```

### Flutter Inspector

```bash
# Launch with inspector
flutter run --debug

# Hot reload: r
# Hot restart: R
# Toggle inspector: i
# Toggle performance overlay: p
```

## Official Resources

- [Flutter Documentation](https://flutter.dev/docs)
- [Dart Language Tour](https://dart.dev/guides/language/language-tour)
- [Flutter Packages](https://pub.dev/)
- [Flutter Cookbook](https://flutter.dev/docs/cookbook)
- [Flutter YouTube Channel](https://www.youtube.com/c/flutterdev)
- [DartPad (Online Editor)](https://dartpad.dev/)
- [Flutter Gallery](https://gallery.flutter.dev/)

## Community and Tools

- [Awesome Flutter](https://github.com/Solido/awesome-flutter)
- [Flutter Community](https://github.com/flutter-community)
- [FlutterFire](https://firebase.flutter.dev/)
- [Very Good CLI](https://github.com/VeryGoodOpenSource/very_good_cli)
- [Mason](https://github.com/felangel/mason)
- [Flutter Gems](https://fluttergems.dev/)