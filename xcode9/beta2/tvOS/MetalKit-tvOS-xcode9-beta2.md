#MetalKit.framework

``` diff
diff -ruN /Applications/Xcode9-beta1.app/Contents/Developer/Platforms/AppleTVOS.platform/Developer/SDKs/AppleTVOS.sdk/System/Library/Frameworks/MetalKit.framework/Headers/MetalKit.apinotes /Applications/Xcode9-beta2.app/Contents/Developer/Platforms/AppleTVOS.platform/Developer/SDKs/AppleTVOS.sdk/System/Library/Frameworks/MetalKit.framework/Headers/MetalKit.apinotes
--- /Applications/Xcode9-beta1.app/Contents/Developer/Platforms/AppleTVOS.platform/Developer/SDKs/AppleTVOS.sdk/System/Library/Frameworks/MetalKit.framework/Headers/MetalKit.apinotes	2017-05-18 22:09:29.000000000 -0400
+++ /Applications/Xcode9-beta2.app/Contents/Developer/Platforms/AppleTVOS.platform/Developer/SDKs/AppleTVOS.sdk/System/Library/Frameworks/MetalKit.framework/Headers/MetalKit.apinotes	2017-06-09 20:24:55.000000000 -0400
@@ -14,11 +14,95 @@
     SwiftWrapper: none
   - Name: MTKModelError
     SwiftWrapper: none
+  - Name: MTKTextureLoaderCallback
+    SwiftName: "MTKTextureLoaderCallback"
+  - Name: MTKTextureLoaderArrayCallback
+    SwiftName: "MTKTextureLoaderArrayCallback"
   Functions:
   - Name: MTKMetalVertexDescriptorFromModelIO
     NullabilityOfRet: N
   - Name: MTKMetalVertexDescriptorFromModelIOWithError
     NullabilityOfRet: N
-
-
-
+  Classes:
+  - Name: MTKTextureLoader
+    Methods:
+    - Selector: "newTextureWithContentsOfURL:options:completionHandler:"
+      MethodKind: Instance
+      Parameters:
+      - Position: 1
+        Type: "NSDictionary <MTKTextureLoaderOption, NSObject *> * _Nullable"
+    - Selector: "newTextureWithName:scaleFactor:bundle:options:completionHandler:"
+      MethodKind: Instance
+      Parameters:
+      - Position: 3
+        Type: "NSDictionary <MTKTextureLoaderOption, NSObject *> * _Nullable"
+    - Selector: "newTextureWithName:scaleFactor:displayGamut:bundle:options:completionHandler:"
+      MethodKind: Instance
+      Parameters:
+      - Position: 4
+        Type: "NSDictionary <MTKTextureLoaderOption, NSObject *> * _Nullable"
+    - Selector: "newTexturesWithContentsOfURLs:options:completionHandler:"
+      MethodKind: Instance
+      Parameters:
+      - Position: 1
+        Type: "NSDictionary <MTKTextureLoaderOption, NSObject *> * _Nullable"
+    - Selector: "newTexturesWithNames:scaleFactor:bundle:options:completionHandler:"
+      MethodKind: Instance
+      Parameters:
+      - Position: 3
+        Type: "NSDictionary <MTKTextureLoaderOption, NSObject *> * _Nullable"
+    - Selector: "newTexturesWithNames:scaleFactor:displayGamut:bundle:options:completionHandler:"
+      MethodKind: Instance
+      Parameters:
+      - Position: 4
+        Type: "NSDictionary <MTKTextureLoaderOption, NSObject *> * _Nullable"
+    - Selector: "newTextureWithData:options:completionHandler:"
+      MethodKind: Instance
+      Parameters:
+      - Position: 1
+        Type: "NSDictionary <MTKTextureLoaderOption, NSObject *> * _Nullable"
+    - Selector: "newTextureWithCGImage:options:completionHandler:"
+      MethodKind: Instance
+      Parameters:
+      - Position: 1
+        Type: "NSDictionary <MTKTextureLoaderOption, NSObject *> * _Nullable"
+    - Selector: "newTextureWithMDLTexture:options:completionHandler:"
+      MethodKind: Instance
+      Parameters:
+      - Position: 1
+        Type: "NSDictionary <MTKTextureLoaderOption, NSObject *> * _Nullable"
+    - Selector: "newTextureWithContentsOfURL:options:error:"
+      MethodKind: Instance
+      Parameters:
+      - Position: 1
+        Type: "NSDictionary <MTKTextureLoaderOption, NSObject *> * _Nullable"
+    - Selector: "newTexturesWithContentsOfURLs:options:error:"
+      MethodKind: Instance
+      Parameters:
+      - Position: 1
+        Type: "NSDictionary <MTKTextureLoaderOption, NSObject *> * _Nullable"
+    - Selector: "newTextureWithData:options:error:"
+      MethodKind: Instance
+      Parameters:
+      - Position: 1
+        Type: "NSDictionary <MTKTextureLoaderOption, NSObject *> * _Nullable"
+    - Selector: "newTextureWithCGImage:options:error:"
+      MethodKind: Instance
+      Parameters:
+      - Position: 1
+        Type: "NSDictionary <MTKTextureLoaderOption, NSObject *> * _Nullable"
+    - Selector: "newTextureWithMDLTexture:options:error:"
+      MethodKind: Instance
+      Parameters:
+      - Position: 1
+        Type: "NSDictionary <MTKTextureLoaderOption, NSObject *> * _Nullable"
+    - Selector: "newTextureWithName:scaleFactor:bundle:options:error:"
+      MethodKind: Instance
+      Parameters:
+      - Position: 3
+        Type: "NSDictionary <MTKTextureLoaderOption, NSObject *> * _Nullable"
+    - Selector: "newTextureWithName:scaleFactor:displayGamut:bundle:options:error:"
+      MethodKind: Instance
+      Parameters:
+      - Position: 4
+        Type: "NSDictionary <MTKTextureLoaderOption, NSObject *> * _Nullable"

```