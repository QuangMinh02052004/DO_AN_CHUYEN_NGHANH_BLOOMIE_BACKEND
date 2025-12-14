# 📱 Shipper API Integration Guide cho Flutter

## 🔐 Authentication

Tất cả API yêu cầu JWT Token với role **"Shipper"**.

### Headers cần thiết:
```dart
{
  'Authorization': 'Bearer $token',
  'Content-Type': 'application/json'
}
```

---

## 🚚 API Endpoints

### 1. Lấy danh sách đơn hàng đang giao

**Endpoint:** `GET /api/ShipperApi/my-deliveries`

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "orderId": 123,
      "orderNumber": "2512095ABC",
      "address": "123 Nguyễn Huệ, Q1, HCM",
      "currentLatitude": 10.7769,
      "currentLongitude": 106.7009,
      "status": "Đang giao hàng"
    }
  ]
}
```

**Flutter Example:**
```dart
Future<List<DeliveryOrder>> getMyDeliveries() async {
  try {
    final response = await dio.get(
      '/api/ShipperApi/my-deliveries',
      options: Options(headers: {'Authorization': 'Bearer $token'})
    );
    
    if (response.data['success']) {
      return (response.data['data'] as List)
          .map((e) => DeliveryOrder.fromJson(e))
          .toList();
    }
    return [];
  } catch (e) {
    print('Error: $e');
    return [];
  }
}
```

---

### 2. Xem chi tiết đơn hàng

**Endpoint:** `GET /api/ShipperApi/order-details/{orderId}`

**Response:**
```json
{
  "success": true,
  "data": {
    "orderId": 123,
    "orderNumber": "2512095ABC",
    "customerInfo": {
      "name": "Nguyễn Văn A",
      "phone": "0901234567",
      "email": "customer@example.com"
    },
    "deliveryInfo": {
      "address": "123 Nguyễn Huệ, Q1, HCM",
      "date": "2024-12-10T00:00:00",
      "notes": "Giao trước 5PM"
    },
    "items": [
      {
        "productName": "Hoa Hồng Đỏ",
        "quantity": 2,
        "unitPrice": 150000,
        "total": 300000,
        "isGift": false
      }
    ],
    "totalAmount": 350000,
    "paymentMethod": "COD",
    "status": "Đang giao hàng"
  }
}
```

**Flutter Example:**
```dart
Future<OrderDetail?> getOrderDetails(int orderId) async {
  try {
    final response = await dio.get(
      '/api/ShipperApi/order-details/$orderId',
      options: Options(headers: {'Authorization': 'Bearer $token'})
    );
    
    if (response.data['success']) {
      return OrderDetail.fromJson(response.data['data']);
    }
    return null;
  } catch (e) {
    print('Error: $e');
    return null;
  }
}
```

---

### 3. Cập nhật vị trí GPS real-time

**Endpoint:** `POST /api/ShipperApi/update-location`

**Request Body:**
```json
{
  "orderId": 123,
  "latitude": 10.7769,
  "longitude": 106.7009,
  "updatedAt": "2024-12-09T10:30:00Z"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Đã cập nhật vị trí thành công.",
  "data": {
    "orderId": 123,
    "latitude": 10.7769,
    "longitude": 106.7009,
    "status": "Đang giao hàng"
  }
}
```

**Flutter Example với Geolocator:**
```dart
import 'package:geolocator/geolocator.dart';

// 1. Thêm permission vào AndroidManifest.xml và Info.plist
// 2. Request permission
Future<void> requestLocationPermission() async {
  bool serviceEnabled = await Geolocator.isLocationServiceEnabled();
  if (!serviceEnabled) {
    return Future.error('Location services are disabled.');
  }

  LocationPermission permission = await Geolocator.checkPermission();
  if (permission == LocationPermission.denied) {
    permission = await Geolocator.requestPermission();
    if (permission == LocationPermission.denied) {
      return Future.error('Location permissions are denied');
    }
  }
}

// 3. Cập nhật vị trí liên tục
StreamSubscription<Position>? positionStream;

void startLocationTracking(int orderId) {
  const locationSettings = LocationSettings(
    accuracy: LocationAccuracy.high,
    distanceFilter: 10, // Cập nhật mỗi 10 mét
  );

  positionStream = Geolocator.getPositionStream(
    locationSettings: locationSettings
  ).listen((Position position) {
    updateLocation(orderId, position.latitude, position.longitude);
  });
}

Future<void> updateLocation(int orderId, double lat, double lng) async {
  try {
    final response = await dio.post(
      '/api/ShipperApi/update-location',
      data: {
        'orderId': orderId,
        'latitude': lat,
        'longitude': lng,
        'updatedAt': DateTime.now().toIso8601String(),
      },
      options: Options(headers: {'Authorization': 'Bearer $token'})
    );
    
    if (response.data['success']) {
      print('Location updated: $lat, $lng');
    }
  } catch (e) {
    print('Error updating location: $e');
  }
}

// 4. Dừng tracking khi không cần
void stopLocationTracking() {
  positionStream?.cancel();
}
```

**pubspec.yaml:**
```yaml
dependencies:
  geolocator: ^10.1.0
```

---

### 4. Upload ảnh bằng chứng giao hàng

**Endpoint:** `POST /api/ShipperApi/upload-delivery-proof/{orderId}`

**Request:** `multipart/form-data`
- Field name: `image`
- File types: JPG, JPEG, PNG
- Max size: 5MB

**Response:**
```json
{
  "success": true,
  "message": "Đã tải ảnh bằng chứng thành công.",
  "data": {
    "imageUrl": "/uploads/delivery-proofs/delivery_proof_123_20241209103000.jpg",
    "fileName": "delivery_proof_123_20241209103000.jpg"
  }
}
```

**Flutter Example với Image Picker:**
```dart
import 'package:image_picker/image_picker.dart';
import 'package:dio/dio.dart';

Future<bool> uploadDeliveryProof(int orderId) async {
  try {
    // 1. Chọn ảnh từ camera hoặc gallery
    final ImagePicker picker = ImagePicker();
    final XFile? image = await picker.pickImage(
      source: ImageSource.camera, // hoặc ImageSource.gallery
      maxWidth: 1920,
      maxHeight: 1080,
      imageQuality: 85,
    );

    if (image == null) return false;

    // 2. Chuẩn bị FormData
    FormData formData = FormData.fromMap({
      'image': await MultipartFile.fromFile(
        image.path,
        filename: 'delivery_proof.jpg',
      ),
    });

    // 3. Upload
    final response = await dio.post(
      '/api/ShipperApi/upload-delivery-proof/$orderId',
      data: formData,
      options: Options(
        headers: {
          'Authorization': 'Bearer $token',
          'Content-Type': 'multipart/form-data',
        }
      ),
    );

    if (response.data['success']) {
      print('Upload success: ${response.data['data']['imageUrl']}');
      return true;
    }
    return false;
  } catch (e) {
    print('Error uploading image: $e');
    return false;
  }
}
```

**pubspec.yaml:**
```yaml
dependencies:
  image_picker: ^1.0.5
  dio: ^5.4.0
```

---

### 5. Xác nhận hoàn thành giao hàng

**Endpoint:** `POST /api/ShipperApi/complete-delivery/{orderId}`

**⚠️ Yêu cầu:** Phải upload ảnh bằng chứng trước!

**Response:**
```json
{
  "success": true,
  "message": "Đã xác nhận hoàn thành giao hàng."
}
```

**Flutter Example:**
```dart
Future<bool> completeDelivery(int orderId) async {
  try {
    final response = await dio.post(
      '/api/ShipperApi/complete-delivery/$orderId',
      options: Options(headers: {'Authorization': 'Bearer $token'})
    );
    
    if (response.data['success']) {
      return true;
    }
    return false;
  } catch (e) {
    if (e is DioException && e.response?.statusCode == 400) {
      // Chưa có ảnh bằng chứng
      print('Error: ${e.response?.data['message']}');
    }
    return false;
  }
}
```

---

## 📋 Quy trình hoàn chỉnh trong Flutter

```dart
class DeliveryFlowService {
  final Dio dio;
  
  // 1. Bắt đầu giao hàng
  Future<void> startDelivery(int orderId) async {
    // Request location permission
    await requestLocationPermission();
    
    // Start GPS tracking
    startLocationTracking(orderId);
    
    // Có thể cập nhật status local
    print('Đã bắt đầu giao đơn $orderId');
  }
  
  // 2. Giao hàng xong
  Future<bool> finishDelivery(int orderId) async {
    // Stop GPS tracking
    stopLocationTracking();
    
    // Upload ảnh bằng chứng
    bool uploaded = await uploadDeliveryProof(orderId);
    if (!uploaded) {
      return false;
    }
    
    // Complete delivery
    bool completed = await completeDelivery(orderId);
    return completed;
  }
}
```

---

## 🎨 UI/UX Suggestions

### 1. Màn hình danh sách đơn hàng
```dart
ListView.builder(
  itemCount: deliveries.length,
  itemBuilder: (context, index) {
    final order = deliveries[index];
    return Card(
      child: ListTile(
        title: Text('Đơn hàng ${order.orderNumber}'),
        subtitle: Text(order.address),
        trailing: ElevatedButton(
          onPressed: () => Navigator.push(context, 
            MaterialPageRoute(builder: (_) => DeliveryScreen(order))
          ),
          child: Text('Giao hàng'),
        ),
      ),
    );
  },
)
```

### 2. Màn hình giao hàng với Map
```dart
import 'package:google_maps_flutter/google_maps_flutter.dart';

GoogleMap(
  initialCameraPosition: CameraPosition(
    target: LatLng(order.latitude, order.longitude),
    zoom: 15,
  ),
  markers: {
    Marker(
      markerId: MarkerId('destination'),
      position: LatLng(order.latitude, order.longitude),
      infoWindow: InfoWindow(title: 'Điểm giao hàng'),
    ),
  },
  myLocationEnabled: true,
  myLocationButtonEnabled: true,
)
```

### 3. Button hoàn thành
```dart
ElevatedButton.icon(
  icon: Icon(Icons.camera_alt),
  label: Text('Chụp ảnh & Hoàn thành'),
  onPressed: () async {
    bool success = await finishDelivery(orderId);
    if (success) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text('Hoàn thành giao hàng!')),
      );
      Navigator.pop(context);
    }
  },
)
```

---

## 🔔 Real-time Notifications (Optional)

Admin có thể nhận real-time updates qua SignalR:
- `ShipperLocationUpdate` - Khi shipper di chuyển
- `DeliveryProofUploaded` - Khi upload ảnh
- `DeliveryCompleted` - Khi hoàn thành

---

## ⚠️ Error Handling

```dart
try {
  // API call
} on DioException catch (e) {
  if (e.response?.statusCode == 401) {
    // Token expired, redirect to login
  } else if (e.response?.statusCode == 404) {
    // Order not found
  } else if (e.response?.statusCode == 400) {
    // Bad request, show error message
    print(e.response?.data['message']);
  } else {
    // Server error
    print('Server error: ${e.message}');
  }
}
```

---

## 📦 Required Packages

```yaml
dependencies:
  dio: ^5.4.0                    # HTTP client
  geolocator: ^10.1.0            # GPS location
  image_picker: ^1.0.5           # Camera/Gallery
  google_maps_flutter: ^2.5.0   # Maps (optional)
  permission_handler: ^11.1.0   # Permissions
```

---

## 🎯 Testing Checklist

- [ ] Login với role Shipper
- [ ] Lấy danh sách đơn hàng
- [ ] Xem chi tiết đơn hàng
- [ ] Request GPS permission
- [ ] Cập nhật vị trí liên tục
- [ ] Chụp/chọn ảnh bằng chứng
- [ ] Upload ảnh thành công
- [ ] Hoàn thành giao hàng
- [ ] Xử lý lỗi khi chưa có ảnh

---

## 📱 Permissions Required

### Android (AndroidManifest.xml)
```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
```

### iOS (Info.plist)
```xml
<key>NSLocationWhenInUseUsageDescription</key>
<string>Cần truy cập vị trí để theo dõi giao hàng</string>
<key>NSCameraUsageDescription</key>
<string>Cần truy cập camera để chụp ảnh bằng chứng giao hàng</string>
<key>NSPhotoLibraryUsageDescription</key>
<string>Cần truy cập thư viện ảnh để chọn ảnh bằng chứng</string>
```

---

## 🚀 Ready to integrate!

Bắt đầu từ màn hình login → danh sách đơn hàng → giao hàng → upload ảnh → hoàn thành! 🎉
