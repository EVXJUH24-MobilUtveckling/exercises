# Övningar - Vecka 3: Plattformar och Enheter

## Mål för veckan

Den här veckan fokuserar vi på plattformsspecifika funktioner, enhetsintegration och att utnyttja mobilenhetens unika möjligheter som kamera, GPS, sensorer och kommunikation med andra appar.

---

### 27. Platform-specifik styling

**Mål:** Förstå hur man skapar olika utseenden för iOS och Android.

**Instruktioner:**
Skapa en komponent som visar olika färger och stilar för iOS och Android med `Platform.select()` och `Platform.OS`.

Om du inte har tillgång till både iOS och Android kan du göra övningen ändå, utan att testa koden på riktigt.

**Krav:**

- iOS: Blå bakgrund (#007AFF), rundade hörn (10px), mjuk skugga
- Android: Grön bakgrund (#4CAF50), mindre rundade hörn (4px), elevation skugga
- Visa aktuell plattform i texten

**Hints:**

- Importera `Platform` från 'react-native'
- Använd `Platform.OS` för att kontrollera plattform: `Platform.OS === 'ios'`
- Använd `Platform.select()` för objekt-baserad plattformsval:

```jsx
backgroundColor: Platform.select({
  ios: "#007AFF",
  android: "#4CAF50",
  default: "#999",
});
```

- iOS skugga: `shadowColor, shadowOffset, shadowOpacity, shadowRadius`
- Android skugga: `elevation: 5`

**Exempel resultat:**

```jsx
<View style={styles.platformBox}>
  <Text>Du använder {Platform.OS}</Text>
  <Text>Version: {Platform.Version}</Text>
</View>;
```

---

### 28. Kamera-integration - Grundläggande

**Mål:** Implementera grundläggande kamera-funktionalitet.

**Instruktioner:**

1. Installera Expo ImagePicker:

```bash
npx expo install expo-image-picker
```

2. Skapa en komponent som låter användaren:
   - Ta ett foto med kameran
   - Välja en bild från galleriet
   - Visa den valda bilden

<details>
  <summary>
    Hints
  </summary>
  <ul>
  <li>Importera: `import * as ImagePicker from 'expo-image-picker';`</li>
  <li>Be om tillstånd först: `ImagePicker.requestCameraPermissionsAsync()`</li>
  <li>Ta foto: `ImagePicker.launchCameraAsync({ mediaTypes: ImagePicker.MediaTypeOptions.Images })`</li>
  <li>Välj från galleri: `ImagePicker.launchImageLibraryAsync()`</li>
  <li>Kontrollera om användaren avbröt: `!result.cancelled`</li>
  <li>Visa bild med `Image` komponent och `source={{ uri: result.uri }}`</li>
  </ul>
</details>

**Exempel struktur:**

```jsx
const [image, setImage] = useState(null);

const takePhoto = async () => {
  // Be om tillstånd
  const { status } = await ImagePicker.requestCameraPermissionsAsync();
  if (status !== "granted") {
    alert("Kameratillstånd krävs!");
    return;
  }

  // Ta foto
  const result = await ImagePicker.launchCameraAsync({
    mediaTypes: ImagePicker.MediaTypeOptions.Images,
    allowsEditing: true,
    aspect: [4, 3],
    quality: 1,
  });

  if (!result.cancelled) {
    setImage(result.uri);
  }
};
```

---

### 29. Plats-funktionalitet - GPS

**Mål:** Hämta och visa användarens position.

**Instruktioner:**

1. Installera Expo Location:

```bash
npx expo install expo-location
```

2. Skapa en komponent som:
   - Hämtar användarens aktuella position
   - Visar koordinater (latitud, longitud)
   - Visar noggrannhet
   - Konverterar koordinater till adress (reverse geocoding)

<details>
  <summary>
    Hints
  </summary>
  <ul>
  <li>Importera: `import * as Location from 'expo-location';`</li>
  <li>Be om tillstånd: `Location.requestForegroundPermissionsAsync()`</li>
  <li>Hämta position: `Location.getCurrentPositionAsync({ accuracy: Location.Accuracy.High })`</li>
  <li>Reverse geocoding: `Location.reverseGeocodeAsync({ latitude, longitude })`</li>
  <li>Hantera loading state medan position hämtas</li>
  <li>Hantera fel om tillstånd nekas eller GPS är avstängt</li>
  </ul>
</details>

**Exempel:**

```jsx
const [location, setLocation] = useState(null);
const [address, setAddress] = useState("");
const [loading, setLoading] = useState(false);

const getLocation = async () => {
  setLoading(true);
  try {
    const { status } = await Location.requestForegroundPermissionsAsync();
    if (status !== "granted") {
      alert("Platstillstånd krävs!");
      return;
    }

    const location = await Location.getCurrentPositionAsync({});
    setLocation(location);

    // Få adress från koordinater
    const addressResponse = await Location.reverseGeocodeAsync({
      latitude: location.coords.latitude,
      longitude: location.coords.longitude,
    });

    if (addressResponse[0]) {
      const addr = addressResponse[0];
      setAddress(`${addr.street} ${addr.streetNumber}, ${addr.city}`);
    }
  } catch (error) {
    alert("Kunde inte hämta position");
  } finally {
    setLoading(false);
  }
};
```

---

### 30. Delningsfunktion - Share API

**Mål:** Implementera innehållsdelning med andra appar.

**Instruktioner:**
Skapa en komponent med olika delningsalternativ:

- Dela enkel text
- Dela text med URL (iOS)
- Dela innehåll från ett foto (om tillgängligt)
- Hantera olika plattformsspecifika alternativ

<details>
  <summary>
    Hints
  </summary>
  <ul>
  <li>`Share` API är inbyggt i React Native: `import { Share } from 'react-native';`</li>
  <li>Grundläggande delning: `Share.share({ message: 'Min text' })`</li>
  <li>iOS stöder separata `message` och `url` fält</li>
  <li>Android kombinerar `message` och `url`</li>
  <li>Hantera resultatet för att se om delning lyckades</li>
  <li>Använd try-catch för felhantering</li>
  </ul>
</details>

**Exempel:**

```jsx
import { Alert, Share } from "react-native";

const shareText = async () => {
  try {
    const result = await Share.share({
      message: "Kolla in denna coola React Native-app!",
      title: "Min App", // iOS endast
      url: "https://reactnative.dev", // iOS endast
    });

    if (result.action === Share.sharedAction) {
      console.log("Innehåll delat!");
    }
  } catch (error) {
    Alert.alert("Fel", "Kunde inte dela innehåll");
  }
};

const sharePhoto = async (imageUri) => {
  try {
    await Share.share({
      message: "Kolla på detta foto!",
      url: imageUri, // iOS
      title: "Mitt foto",
    });
  } catch (error) {
    console.log("Fel vid bilddelning:", error);
  }
};
```

---

### 31. Fil-hantering - Läsa och skriva

**Mål:** Arbeta med filsystemet för att spara och ladda data.

**Instruktioner:**

1. Installera Expo FileSystem:

```bash
npx expo install expo-file-system
```

2. Skapa en enkel anteckningsapp som:

- Sparar text till en fil
- Laddar sparad text vid appstart
- Visar när filen senast sparades
- Hanterar fel vid filoperationer

<details>
  <summary>
    Hints
  </summary>
  <ul>
  <li>Importera: `import * as FileSystem from 'expo-file-system';`</li>
  <li>Filsökväg: `FileSystem.documentDirectory + 'notes.txt'`</li>
  <li>Spara fil: `FileSystem.writeAsStringAsync(filePath, content)`</li>
  <li>Läs fil: `FileSystem.readAsStringAsync(filePath)`</li>
  <li>Kontrollera om fil finns: `FileSystem.getInfoAsync(filePath)`</li>
  <li>Använd JSON för komplex data: `JSON.stringify()` och `JSON.parse()`</li>
  </ul>
</details>

**Exempel:**

```jsx
import * as FileSystem from "expo-file-system";

const NOTES_FILE = FileSystem.documentDirectory + "my-notes.txt";

const saveNote = async (noteText) => {
  try {
    await FileSystem.writeAsStringAsync(NOTES_FILE, noteText);
    alert("Anteckning sparad!");
  } catch (error) {
    console.error("Fel vid sparande:", error);
    alert("Kunde inte spara anteckning");
  }
};

const loadNote = async () => {
  try {
    const fileInfo = await FileSystem.getInfoAsync(NOTES_FILE);
    if (fileInfo.exists) {
      const content = await FileSystem.readAsStringAsync(NOTES_FILE);
      return content;
    }
    return "";
  } catch (error) {
    console.error("Fel vid laddning:", error);
    return "";
  }
};
```

---

### 32. Länka till andra appar - Deep Links

**Mål:** Öppna andra appar från din React Native-app.

**Instruktioner:**
Skapa en komponent med knappar som:

- Ringer ett telefonnummer
- Skickar ett SMS
- Öppnar email-appen med förfylld mottagare
- Öppnar kartor med en specifik adress
- Öppna webbläsare med en URL

<details>
  <summary>
    Hints
  </summary>
  <ul>
  <li>Använd `Linking` API: `import { Linking } from 'react-native';`</li>
  <li>Kontrollera om URL kan öppnas: `Linking.canOpenURL(url)`</li>
  <li>Öppna URL: `Linking.openURL(url)`</li>
  <li>URL-scheman:
    <ul>
      <li>Telefon: `tel:+46701234567`</li>
      <li>SMS: `sms:+46701234567` (iOS: `sms:+46701234567&body=meddelande`)</li>
      <li>Email: `mailto:test@example.com?subject=Ämne&body=Meddelande`</li>
      <li>Kartor: `maps:0,0?q=Stockholm` (iOS), `geo:0,0?q=Stockholm` (Android)</li>
    </ul>
  </li>
  </ul>
</details>

**Exempel:**

```jsx
import { Alert, Linking, Platform } from "react-native";

const makePhoneCall = async (phoneNumber) => {
  const url = `tel:${phoneNumber}`;

  try {
    const supported = await Linking.canOpenURL(url);
    if (supported) {
      await Linking.openURL(url);
    } else {
      Alert.alert("Fel", "Kan inte ringa från denna enhet");
    }
  } catch (error) {
    console.error("Telefonfel:", error);
  }
};

const sendSMS = async (phoneNumber, message) => {
  const url = Platform.select({
    ios: `sms:${phoneNumber}&body=${encodeURIComponent(message)}`,
    android: `sms:${phoneNumber}?body=${encodeURIComponent(message)}`,
  });

  try {
    await Linking.openURL(url);
  } catch (error) {
    Alert.alert("Fel", "Kunde inte öppna SMS-app");
  }
};

const openMaps = async (address) => {
  const encodedAddress = encodeURIComponent(address);
  const url = Platform.select({
    ios: `maps:0,0?q=${encodedAddress}`,
    android: `geo:0,0?q=${encodedAddress}`,
  });

  try {
    const supported = await Linking.canOpenURL(url);
    if (supported) {
      await Linking.openURL(url);
    } else {
      // Fallback till webbaserad karta
      const webUrl = `https://maps.google.com/?q=${encodedAddress}`;
      await Linking.openURL(webUrl);
    }
  } catch (error) {
    console.error("Kartfel:", error);
  }
};
```

---

### 33. Sensorer och Haptik

**Mål:** Integrera enhetssensorer och haptisk feedback.

**Instruktioner:**

1. Installera Expo-sensorer:

```bash
npx expo install expo-sensors expo-haptics
```

2. Skapa en "skak-för-att-återställa" funktion som:
   - Lyssnar på accelerometer-data
   - Detekterar när enheten skakas
   - Ger haptisk feedback vid skakning
   - Återställer någon data (t.ex. en räknare)

<details>
  <summary>
    Hints
  </summary>
  <ul>
  <li>Importera: `import { DeviceMotion } from 'expo-sensors';` och `import * as Haptics from 'expo-haptics';`</li>
  <li>Lyssna på rörelse: `DeviceMotion.addListener(data => { /* hantera data */ })`</li>
  <li>Sätt uppdateringsfrekvens: `DeviceMotion.setUpdateInterval(100)`</li>
  <li>Beräkna total acceleration: `Math.sqrt(x*x + y*y + z*z)`</li>
  <li>Haptisk feedback: `Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Medium)`</li>
  <li>Glöm inte att ta bort listeners i cleanup</li>
  </ul>
</details>

**Exempel:**

```jsx
import * as Haptics from "expo-haptics";
import { DeviceMotion } from "expo-sensors";
import { useEffect, useState } from "react";

function ShakeDetector() {
  const [shakeCount, setShakeCount] = useState(0);
  const [subscription, setSubscription] = useState(null);

  useEffect(() => {
    // Starta lyssning
    const startListening = () => {
      DeviceMotion.setUpdateInterval(100);

      const sub = DeviceMotion.addListener((motionData) => {
        const { x, y, z } = motionData.acceleration || { x: 0, y: 0, z: 0 };
        const totalAcceleration = Math.sqrt(x * x + y * y + z * z);

        // Detektera skakning (tröskel kan behöva justeras)
        if (totalAcceleration > 2.0) {
          console.log("Skakning detekterad!");
          setShakeCount(prev => prev + 1);

          // Haptisk feedback
          Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Heavy);
        }
      });

      setSubscription(sub);
    };

    startListening();

    // Cleanup
    return () => {
      subscription && subscription.remove();
    };
  }, []);

  const resetCounter = () => {
    setShakeCount(0);
    Haptics.notificationAsync(Haptics.NotificationFeedbackType.Success);
  };

  return (
    <View>
      <Text>Skakningar: {shakeCount}</Text>
      <Text>Skaka telefonen för att öka räknaren!</Text>
      <Button title="Återställ" onPress={resetCounter} />
    </View>
  );
}
```

---

### 34. Kombinerat projekt - Resedagbok

**Mål:** Kombinera flera vecka 3-koncept i en sammanhängande app.

**Instruktioner:**
Skapa en "Resedagbok"-app som kombinerar:

- Ta foto av platser du besöker
- Automatisk GPS-tagging av foton
- Spara dagboksinlägg till fil
- Dela inlägg med andra appar
- Plattformsspecifik styling

**Funktionalitet:**

1. Lista över dagboksinlägg
2. Lägg till nytt inlägg (foto + text + automatisk plats)
3. Visa inlägg med karta-länk till platsen
4. Dela inlägg som text + bild
5. Persistent lagring mellan appsessioner

<details>
  <summary>
    Hints
  </summary>
  <ul>
  <li>Använd `useState` för att hålla lista över inlägg</li>
  <li>Kombinera alla tekniker från tidigare övningar</li>
  <li>Strukturera data som objekt: `{ id, title, text, imageUri, location, timestamp }`</li>
  <li>Använd `FlatList` för att visa inlägg</li>
  <li>Implementera "Pull to Refresh" för att ladda sparade inlägg</li>
  <li>Lägg till loading states för bättre UX</li>
  </ul>
</details>

**Exempel datastruktur:**

```jsx
const diaryEntry = {
  id: Date.now().toString(),
  title: "Besök i Stockholm",
  text: "Fantastisk dag i huvudstaden!",
  imageUri: "file://path/to/photo.jpg",
  location: {
    latitude: 59.3293,
    longitude: 18.0686,
    address: "Stockholm, Sverige",
  },
  timestamp: new Date().toISOString(),
};
```

---

### 35. Offline-detektering

**Mål:** Hantera nätverksstatus och offline-funktionalitet.

**Instruktioner:**

1. Installera NetInfo:

```bash
npx expo install @react-native-community/netinfo
```

2. Skapa en komponent som:
   - Visar aktuell nätverksstatus
   - Indikerar när appen är offline
   - Sparar data lokalt när offline
   - Synkroniserar data när online igen

<details>
  <summary>
    Hints
  </summary>
  <ul>
  <li>Importera: `import NetInfo from '@react-native-community/netinfo';`</li>
  <li>Lyssna på nätverksförändringar: `NetInfo.addEventListener(state => { /* hantera */ })`</li>
  <li>Kontrollera status: `state.isConnected` och `state.type`</li>
  <li>Visa offline-banner när nätverket är nere</li>
  <li>Använd AsyncStorage för offline-data</li>
  </ul>
</details>

**Exempel:**

```jsx
import NetInfo from "@react-native-community/netinfo";
import { useEffect, useState } from "react";

function NetworkStatus() {
  const [isConnected, setIsConnected] = useState(true);
  const [networkType, setNetworkType] = useState("unknown");

  useEffect(() => {
    // Första kontrollen
    NetInfo.fetch().then(state => {
      setIsConnected(state.isConnected);
      setNetworkType(state.type);
    });

    // Lyssna på förändringar
    const unsubscribe = NetInfo.addEventListener(state => {
      console.log("Network state:", state);
      setIsConnected(state.isConnected);
      setNetworkType(state.type);
    });

    return () => unsubscribe();
  }, []);

  return (
    <View>
      {!isConnected && (
        <View style={styles.offlineBanner}>
          <Text style={styles.offlineText}>📵 Offline-läge</Text>
        </View>
      )}
      <Text>Status: {isConnected ? "Online" : "Offline"}</Text>
      <Text>Typ: {networkType}</Text>
    </View>
  );
}
```

---

## Felsökning och tips

**Tillståndshantering:**

- Alltid kontrollera tillstånd innan du använder känsliga funktioner
- Hantera både nekade tillstånd och systemfel
- Be om tillstånd vid rätt tidpunkt (inte vid app-start)

**Performance-tips:**

- Ta bort event listeners i cleanup (useEffect return)
- Använd throttling för sensorer som uppdaterar ofta
- Komprimera bilder för att spara utrymme

**Debugging-tips:**

- Använd `console.log()` för att följa dataflöden
- Testa på riktig enhet för sensor- och kamerafunktioner
- Simulatorer har begränsade sensorer

**Plattformsskillnader att tänka på:**

- iOS och Android har olika tillståndsmodeller
- URL-scheman fungerar olika mellan plattformar
- Filsökvägar kan variera
- Haptisk feedback är olika stark

**Nästa steg:**
När du behärskar enhetsintegration är du redo för Vecka 4 där vi fokuserar på API-integration, säkerhet och prestandaoptimering!
