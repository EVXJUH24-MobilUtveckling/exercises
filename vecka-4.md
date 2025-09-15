# Övningar - Vecka 4: Avancerade funktioner

## Mål för veckan

Den här veckan fokuserar vi på professionell app-utveckling med API-integration, säkerhet, prestandaoptimering, tillgänglighet och robust felhantering. Du kommer lära dig att bygga produktionsklara mobilappar.

---

### 36. API-anrop grundläggande - GET requests

**Mål:** Implementera grundläggande API-kommunikation med robust felhantering.

**Instruktioner:**
Skapa en komponent som hämtar data från `https://jsonplaceholder.typicode.com/posts` och visar resultatet i en lista.

**Krav:**

- Loading state medan data hämtas
- Felhantering med användarvänliga meddelanden
- Pull-to-refresh funktionalitet
- Hantera olika HTTP-status koder

<details>
  <summary>
    Hints
  </summary>
  <ul>
  <li>Använd `fetch()` API för HTTP-anrop</li>
  <li>Implementera loading state med `useState`</li>
  <li>Använd `useEffect` för att hämta data vid komponent-mount</li>
  <li>Kontrollera `response.ok` för att hantera HTTP-fel</li>
  <li>Använd `RefreshControl` för pull-to-refresh</li>
  </ul>
</details>

**Exempel struktur:**

```javascript
function PostsList() {
  const [posts, setPosts] = useState([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);
  const [refreshing, setRefreshing] = useState(false);

  const fetchPosts = async () => {
    setLoading(true);
    setError(null);

    try {
      const response = await fetch(
        "https://jsonplaceholder.typicode.com/posts",
      );

      if (!response.ok) {
        throw new Error(`HTTP error! status: ${response.status}`);
      }

      const data = await response.json();
      setPosts(data.slice(0, 10)); // Begränsa till 10 poster
    } catch (err) {
      console.error("API Error:", err);
      setError("Kunde inte hämta data. Kontrollera din internetanslutning.");
    } finally {
      setLoading(false);
    }
  };

  const onRefresh = async () => {
    setRefreshing(true);
    await fetchPosts();
    setRefreshing(false);
  };

  useEffect(() => {
    fetchPosts();
  }, []);

  if (loading && !refreshing) {
    return (
      <View style={styles.centerContainer}>
        <ActivityIndicator size="large" color="#007AFF" />
        <Text>Hämtar inlägg...</Text>
      </View>
    );
  }

  if (error) {
    return (
      <View style={styles.centerContainer}>
        <Text style={styles.errorText}>{error}</Text>
        <Button title="Försök igen" onPress={fetchPosts} />
      </View>
    );
  }

  return (
    <FlatList
      data={posts}
      keyExtractor={(item) => item.id.toString()}
      refreshControl={
        <RefreshControl refreshing={refreshing} onRefresh={onRefresh} />
      }
      renderItem={({ item }) => (
        <View style={styles.postCard}>
          <Text style={styles.postTitle}>{item.title}</Text>
          <Text style={styles.postBody}>{item.body}</Text>
        </View>
      )}
    />
  );
}
```

---

### 37. Advanced API - POST och PUT requests

**Mål:** Implementera fullständig CRUD-funktionalitet med API.

**Instruktioner:**
Utöka posts-appen med möjlighet att:

- Skapa nya posts (POST)
- Uppdatera befintliga posts (PUT)
- Ta bort posts (DELETE)
- Hantera olika API-svar och status koder

<details>
  <summary>
    Hints
  </summary>
  <ul>
  <li>POST request: `method: 'POST', body: JSON.stringify(data), headers: {'Content-Type': 'application/json'}`</li>
  <li>PUT request för uppdateringar: `method: 'PUT'`</li>
  <li>DELETE request: `method: 'DELETE'`</li>
  <li>Uppdatera lokal state optimistically (innan API-svar kommer)</li>
  <li>Återställ vid API-fel</li>
  </ul>
</details>

**Exempel POST function:**

```javascript
const createPost = async (newPost) => {
  try {
    setLoading(true);

    const response = await fetch("https://jsonplaceholder.typicode.com/posts", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        title: newPost.title,
        body: newPost.body,
        userId: 1,
      }),
    });

    if (!response.ok) {
      throw new Error(`Failed to create post: ${response.status}`);
    }

    const createdPost = await response.json();

    // Uppdatera lokal state
    setPosts(prevPosts => [createdPost, ...prevPosts]);

    Alert.alert("Framgång", "Inlägg skapat!");
  } catch (error) {
    console.error("Create post error:", error);
    Alert.alert("Fel", "Kunde inte skapa inlägg");
  } finally {
    setLoading(false);
  }
};

const updatePost = async (postId, updatedData) => {
  try {
    const response = await fetch(
      `https://jsonplaceholder.typicode.com/posts/${postId}`,
      {
        method: "PUT",
        headers: {
          "Content-Type": "application/json",
        },
        body: JSON.stringify(updatedData),
      },
    );

    if (!response.ok) {
      throw new Error(`Failed to update post: ${response.status}`);
    }

    const updatedPost = await response.json();

    // Uppdatera lokal state
    setPosts(prevPosts =>
      prevPosts.map(post =>
        post.id === postId ? { ...post, ...updatedPost } : post
      )
    );
  } catch (error) {
    console.error("Update post error:", error);
    Alert.alert("Fel", "Kunde inte uppdatera inlägg");
  }
};
```

---

### 38. Säker autentisering - Login system

**Mål:** Implementera ett säkert autentiseringssystem.

**Instruktioner:**

1. Installera säker lagring:

```bash
npx expo install expo-secure-store @react-native-async-storage/async-storage
```

2. Skapa ett login-system med:
   - Inloggningsformulär med validering
   - Säker lagring av tokens
   - Automatic token refresh
   - Logout-funktionalitet
   - Protected routes

<details>
  <summary>
    Hints
  </summary>
  <ul>
  <li>Använd `SecureStore` för känsliga data (tokens)</li>
  <li>Använd `AsyncStorage` för icke-känslig data (användarinfo)</li>
  <li>Implementera input-validering (email format, lösenordsstyrka)</li>
  <li>Hash lösenord innan du skickar dem (använd en salt)</li>
  <li>Implementera JWT token expiry checking</li>
  </ul>
</details>

**Exempel auth service:**

```javascript
import AsyncStorage from "@react-native-async-storage/async-storage";
import * as SecureStore from "expo-secure-store";

class AuthService {
  async login(email, password) {
    try {
      // Grundläggande validering
      if (!this.validateEmail(email)) {
        throw new Error("Ogiltigt email-format");
      }

      if (password.length < 6) {
        throw new Error("Lösenord måste vara minst 6 tecken");
      }

      // Simulerat API-anrop (ersätt med riktigt API)
      const response = await fetch("https://your-api.com/auth/login", {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
        },
        body: JSON.stringify({ email, password }),
      });

      if (!response.ok) {
        const errorData = await response.json();
        throw new Error(errorData.message || "Inloggning misslyckades");
      }

      const data = await response.json();

      // Spara tokens säkert
      await SecureStore.setItemAsync("accessToken", data.accessToken);
      await SecureStore.setItemAsync("refreshToken", data.refreshToken);

      // Spara användarinfo (icke-känslig data)
      await AsyncStorage.setItem("user", JSON.stringify(data.user));

      return data;
    } catch (error) {
      console.error("Login error:", error);
      throw error;
    }
  }

  async logout() {
    try {
      // Ta bort all sparad data
      await SecureStore.deleteItemAsync("accessToken");
      await SecureStore.deleteItemAsync("refreshToken");
      await AsyncStorage.removeItem("user");
    } catch (error) {
      console.error("Logout error:", error);
    }
  }

  async getAccessToken() {
    try {
      const token = await SecureStore.getItemAsync("accessToken");

      // Kontrollera om token behöver förnyas
      if (token && this.isTokenExpired(token)) {
        return await this.refreshToken();
      }

      return token;
    } catch (error) {
      console.error("Get token error:", error);
      return null;
    }
  }

  validateEmail(email) {
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    return emailRegex.test(email);
  }

  isTokenExpired(token) {
    try {
      // Enkelt JWT expiry check (i production, använd ett JWT library)
      const payload = JSON.parse(atob(token.split(".")[1]));
      const currentTime = Date.now() / 1000;
      return payload.exp < currentTime;
    } catch (error) {
      return true; // Om vi inte kan parsa, anta att den är utgången
    }
  }

  async refreshToken() {
    try {
      const refreshToken = await SecureStore.getItemAsync("refreshToken");
      if (!refreshToken) {
        throw new Error("Ingen refresh token");
      }

      const response = await fetch("https://your-api.com/auth/refresh", {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
          "Authorization": `Bearer ${refreshToken}`,
        },
      });

      if (!response.ok) {
        // Refresh token är ogiltig, logga ut användaren
        await this.logout();
        throw new Error("Session utgången");
      }

      const data = await response.json();

      // Spara nya tokens
      await SecureStore.setItemAsync("accessToken", data.accessToken);
      await SecureStore.setItemAsync("refreshToken", data.refreshToken);

      return data.accessToken;
    } catch (error) {
      console.error("Token refresh failed:", error);
      await this.logout();
      throw error;
    }
  }
}

// Användning:
const authService = new AuthService();

function LoginScreen() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [loading, setLoading] = useState(false);
  const [errors, setErrors] = useState({});

  const handleLogin = async () => {
    setLoading(true);
    setErrors({});

    try {
      await authService.login(email, password);
      // Navigera till huvudskärmen
      navigation.replace("Home");
    } catch (error) {
      setErrors({ general: error.message });
    } finally {
      setLoading(false);
    }
  };

  return (
    <View style={styles.container}>
      <Text style={styles.title}>Logga in</Text>

      <TextInput
        style={[styles.input, errors.email && styles.inputError]}
        placeholder="Email"
        value={email}
        onChangeText={setEmail}
        keyboardType="email-address"
        autoCapitalize="none"
      />
      {errors.email && <Text style={styles.errorText}>{errors.email}</Text>}

      <TextInput
        style={[styles.input, errors.password && styles.inputError]}
        placeholder="Lösenord"
        value={password}
        onChangeText={setPassword}
        secureTextEntry
        autoCapitalize="none"
      />
      {errors.password && (
        <Text style={styles.errorText}>{errors.password}</Text>
      )}

      {errors.general && <Text style={styles.errorText}>{errors.general}</Text>}

      <TouchableOpacity
        style={[styles.button, loading && styles.buttonDisabled]}
        onPress={handleLogin}
        disabled={loading}
      >
        {loading
          ? <ActivityIndicator color="#fff" />
          : <Text style={styles.buttonText}>Logga in</Text>}
      </TouchableOpacity>
    </View>
  );
}
```

---

### 39. Offline-support med cache

**Mål:** Implementera smart cache-funktionalitet för offline-användning.

**Instruktioner:**
Skapa ett cache-system som:

- Sparar API-data lokalt
- Visar cachad data när offline
- Synkroniserar data när online igen
- Hanterar cache-expiry
- Indikerar när data kommer från cache

<details>
  <summary>
    Hints
  </summary>
  <ul>
  <li>Använd `AsyncStorage` för cache</li>
  <li>Inkludera timestamp för cache-expiry</li>
  <li>Lyssna på network status changes</li>
  <li>Implementera queue för offline API calls</li>
  <li>Visa indikation för cached vs fresh data</li>
  </ul>
</details>

**Exempel cache manager:**

```javascript
import AsyncStorage from "@react-native-async-storage/async-storage";
import NetInfo from "@react-native-community/netinfo";

class CacheManager {
  constructor() {
    this.isOnline = true;
    this.offlineQueue = [];
    this.setupNetworkListener();
  }

  setupNetworkListener() {
    NetInfo.addEventListener(state => {
      const wasOffline = !this.isOnline;
      this.isOnline = state.isConnected;

      // Om vi kom online, bearbeta offline-kön
      if (wasOffline && this.isOnline) {
        this.processOfflineQueue();
      }
    });
  }

  async fetchWithCache(url, cacheKey, maxAge = 3600000) { // 1 timme default
    const cacheData = await this.getFromCache(cacheKey);
    const now = Date.now();

    // Om offline, returnera cache om den finns
    if (!this.isOnline) {
      if (cacheData) {
        return { data: cacheData.data, fromCache: true, offline: true };
      } else {
        throw new Error("Ingen internetanslutning och ingen cachad data");
      }
    }

    // Om cache är giltig och vi är online, returnera cache men hämta nytt i bakgrunden
    if (cacheData && (now - cacheData.timestamp) < maxAge) {
      // Hämta nytt data i bakgrunden
      this.backgroundFetch(url, cacheKey).catch(console.error);
      return { data: cacheData.data, fromCache: true };
    }

    // Hämta fresh data från API
    try {
      const response = await fetch(url);
      if (!response.ok) {
        throw new Error(`HTTP error! status: ${response.status}`);
      }

      const data = await response.json();

      // Cacha resultatet
      await this.saveToCache(cacheKey, data);

      return { data, fromCache: false };
    } catch (error) {
      // Om API-anrop misslyckas, returnera gammal cache om den finns
      if (cacheData) {
        return { data: cacheData.data, fromCache: true, stale: true };
      }
      throw error;
    }
  }

  async saveToCache(key, data) {
    try {
      const cacheEntry = {
        data,
        timestamp: Date.now(),
      };
      await AsyncStorage.setItem(`cache_${key}`, JSON.stringify(cacheEntry));
    } catch (error) {
      console.error("Cache save error:", error);
    }
  }

  async getFromCache(key) {
    try {
      const cached = await AsyncStorage.getItem(`cache_${key}`);
      return cached ? JSON.parse(cached) : null;
    } catch (error) {
      console.error("Cache read error:", error);
      return null;
    }
  }

  async backgroundFetch(url, cacheKey) {
    try {
      const response = await fetch(url);
      if (response.ok) {
        const data = await response.json();
        await this.saveToCache(cacheKey, data);
      }
    } catch (error) {
      console.error("Background fetch error:", error);
    }
  }

  async addToOfflineQueue(url, method, data) {
    const request = {
      id: Date.now(),
      url,
      method,
      data,
      timestamp: Date.now(),
    };

    this.offlineQueue.push(request);
    await AsyncStorage.setItem(
      "offlineQueue",
      JSON.stringify(this.offlineQueue),
    );
  }

  async processOfflineQueue() {
    try {
      const savedQueue = await AsyncStorage.getItem("offlineQueue");
      if (savedQueue) {
        this.offlineQueue = JSON.parse(savedQueue);
      }

      for (const request of this.offlineQueue) {
        try {
          await fetch(request.url, {
            method: request.method,
            headers: {
              "Content-Type": "application/json",
            },
            body: request.data ? JSON.stringify(request.data) : undefined,
          });

          // Ta bort lyckad request från kön
          this.offlineQueue = this.offlineQueue.filter(r =>
            r.id !== request.id
          );
        } catch (error) {
          console.error("Offline queue processing error:", error);
        }
      }

      // Spara uppdaterad kö
      await AsyncStorage.setItem(
        "offlineQueue",
        JSON.stringify(this.offlineQueue),
      );
    } catch (error) {
      console.error("Process offline queue error:", error);
    }
  }
}

// Användning:
const cacheManager = new CacheManager();

function PostsWithCache() {
  const [posts, setPosts] = useState([]);
  const [loading, setLoading] = useState(false);
  const [fromCache, setFromCache] = useState(false);

  const fetchPosts = async () => {
    setLoading(true);
    try {
      const result = await cacheManager.fetchWithCache(
        "https://jsonplaceholder.typicode.com/posts",
        "posts",
        300000, // 5 minuter cache
      );

      setPosts(result.data);
      setFromCache(result.fromCache);
    } catch (error) {
      Alert.alert("Fel", error.message);
    } finally {
      setLoading(false);
    }
  };

  return (
    <View>
      {fromCache && (
        <View style={styles.cacheNotice}>
          <Text>📱 Data från cache</Text>
        </View>
      )}
      {/* Visa posts här */}
    </View>
  );
}
```

---

### 40. Performance-optimering - React.memo och hooks

**Mål:** Optimera app-prestanda med React.memo, useCallback och useMemo.

**Instruktioner:**
Optimera en långsam lista-komponent genom att:

- Implementera React.memo för list items
- Använda useCallback för event handlers
- Använda useMemo för tunga beräkningar
- Implementera virtualisering för stora listor

**Före (långsam kod):**

```javascript
function SlowList() {
  const [items, setItems] = useState(generateLargeDataSet());
  const [filter, setFilter] = useState("");

  // Denna funktion skapas om varje render
  const handleItemPress = (itemId) => {
    console.log("Item pressed:", itemId);
  };

  // Denna beräkning görs varje render
  const filteredItems = items.filter(item =>
    item.name.toLowerCase().includes(filter.toLowerCase())
  );

  // Denna komponent re-renderar för varje item-förändring
  const ListItem = ({ item }) => (
    <TouchableOpacity onPress={() => handleItemPress(item.id)}>
      <Text>{item.name}</Text>
      <Text>{item.description}</Text>
    </TouchableOpacity>
  );

  return (
    <FlatList
      data={filteredItems}
      renderItem={({ item }) => <ListItem item={item} />}
    />
  );
}
```

**Efter (optimerad kod):**

```javascript
// Memoized list item komponent
const ListItem = React.memo(({ item, onPress }) => {
  console.log("ListItem render:", item.id); // För att se re-renders

  return (
    <TouchableOpacity
      style={styles.listItem}
      onPress={() => onPress(item.id)}
      activeOpacity={0.7}
    >
      <Text style={styles.itemName}>{item.name}</Text>
      <Text style={styles.itemDescription}>{item.description}</Text>
    </TouchableOpacity>
  );
});

function OptimizedList() {
  const [items, setItems] = useState(() => generateLargeDataSet()); // Lazy initial state
  const [filter, setFilter] = useState("");

  // Memoized filter calculation
  const filteredItems = useMemo(() => {
    console.log("Filtering items..."); // För att se när filtrering sker

    if (!filter) return items;

    return items.filter(item =>
      item.name.toLowerCase().includes(filter.toLowerCase())
    );
  }, [items, filter]);

  // Memoized event handler
  const handleItemPress = useCallback((itemId) => {
    console.log("Item pressed:", itemId);
    // Navigera eller utför action
  }, []);

  // Memoized render function
  const renderItem = useCallback(({ item }) => (
    <ListItem
      item={item}
      onPress={handleItemPress}
    />
  ), [handleItemPress]);

  // Memoized key extractor
  const keyExtractor = useCallback((item) => item.id.toString(), []);

  return (
    <View style={styles.container}>
      <TextInput
        style={styles.searchInput}
        placeholder="Filtrera..."
        value={filter}
        onChangeText={setFilter}
      />

      <FlatList
        data={filteredItems}
        renderItem={renderItem}
        keyExtractor={keyExtractor}
        // Performance optimizations
        removeClippedSubviews={true}
        maxToRenderPerBatch={10}
        windowSize={5}
        initialNumToRender={10}
        getItemLayout={(data, index) => ({
          length: 80, // Fast item height
          offset: 80 * index,
          index,
        })}
        // Update optimization
        updateCellsBatchingPeriod={50}
        // Memory optimization
        onEndReachedThreshold={0.5}
      />
    </View>
  );
}

// Hjälpfunktion för att generera test-data
function generateLargeDataSet() {
  return Array.from({ length: 1000 }, (_, index) => ({
    id: index,
    name: `Item ${index}`,
    description: `Description for item ${index}`,
  }));
}
```

**Performance mätning:**

```javascript
import { Performance } from "react-native-performance";

// Mät render-tid
function MeasuredComponent() {
  useEffect(() => {
    const mark = Performance.mark("component-render-start");

    return () => {
      Performance.measure("component-render", mark);
    };
  }, []);

  // Komponent innehåll...
}
```

---

### 41. Accessibility - Skärmläsarstöd

**Mål:** Implementera fullständigt tillgänglighetsstöd.

**Instruktioner:**
Gör en befintlig komponent helt tillgänglig genom att lägga till:

- Accessibility labels och hints
- Proper focus management
- Screen reader navigation
- Semantic markup
- High contrast support

**Exempel - Tillgänglig form:**

```javascript
import { AccessibilityInfo } from "react-native";

function AccessibleForm() {
  const [name, setName] = useState("");
  const [email, setEmail] = useState("");
  const [errors, setErrors] = useState({});

  // Referens för fokushantering
  const emailInputRef = useRef();

  const validateAndSubmit = () => {
    const newErrors = {};

    if (!name.trim()) {
      newErrors.name = "Namn är obligatoriskt";
    }

    if (!email.trim()) {
      newErrors.email = "Email är obligatorisk";
    } else if (!validateEmail(email)) {
      newErrors.email = "Ange en giltig email-adress";
    }

    setErrors(newErrors);

    if (Object.keys(newErrors).length > 0) {
      // Meddela skärmläsare om fel
      const errorMessages = Object.values(newErrors).join(". ");
      AccessibilityInfo.announceForAccessibility(
        `Valideringsfel: ${errorMessages}`,
      );

      // Fokusera på första fältets med fel
      if (newErrors.name) {
        // Fokus kod här om det behövs
      } else if (newErrors.email && emailInputRef.current) {
        emailInputRef.current.focus();
      }

      return;
    }

    // Lyckad submit
    AccessibilityInfo.announceForAccessibility(
      "Formulär skickat framgångsrikt",
    );
    handleSubmit({ name, email });
  };

  return (
    <ScrollView
      style={styles.container}
      contentContainerStyle={styles.contentContainer}
    >
      {/* Semantisk header */}
      <Text
        style={styles.formTitle}
        accessibilityRole="header"
        accessibilityLevel={1}
      >
        Kontaktformulär
      </Text>

      <Text
        style={styles.formDescription}
        accessibilityRole="text"
      >
        Fyll i dina uppgifter för att komma i kontakt med oss
      </Text>

      {/* Namn-fält */}
      <View style={styles.inputGroup}>
        <Text
          style={styles.label}
          nativeID="nameLabel"
        >
          Namn *
        </Text>
        <TextInput
          style={[
            styles.input,
            errors.name && styles.inputError,
          ]}
          value={name}
          onChangeText={setName}
          placeholder="Ange ditt fullständiga namn"
          placeholderTextColor="#666"
          // Accessibility props
          accessible={true}
          accessibilityLabel="Namn, obligatoriskt fält"
          accessibilityLabelledBy="nameLabel"
          accessibilityRequired={true}
          accessibilityInvalid={!!errors.name}
          accessibilityErrorMessage={errors.name}
          accessibilityHint="Ange ditt förnamn och efternamn"
          // Keyboard och input props
          autoCapitalize="words"
          autoCorrect={false}
          returnKeyType="next"
          onSubmitEditing={() => emailInputRef.current?.focus()}
        />

        {errors.name && (
          <Text
            style={styles.errorText}
            accessibilityRole="alert"
            accessibilityLiveRegion="assertive"
          >
            ❌ {errors.name}
          </Text>
        )}
      </View>

      {/* Email-fält */}
      <View style={styles.inputGroup}>
        <Text
          style={styles.label}
          nativeID="emailLabel"
        >
          Email *
        </Text>
        <TextInput
          ref={emailInputRef}
          style={[
            styles.input,
            errors.email && styles.inputError,
          ]}
          value={email}
          onChangeText={setEmail}
          placeholder="din@email.com"
          placeholderTextColor="#666"
          // Accessibility props
          accessible={true}
          accessibilityLabel="Email-adress, obligatoriskt fält"
          accessibilityLabelledBy="emailLabel"
          accessibilityRequired={true}
          accessibilityInvalid={!!errors.email}
          accessibilityErrorMessage={errors.email}
          accessibilityHint="Ange din email-adress för kontakt"
          // Input props
          keyboardType="email-address"
          autoCapitalize="none"
          autoCorrect={false}
          autoCompleteType="email"
          returnKeyType="send"
          onSubmitEditing={validateAndSubmit}
        />

        {errors.email && (
          <Text
            style={styles.errorText}
            accessibilityRole="alert"
            accessibilityLiveRegion="assertive"
          >
            ❌ {errors.email}
          </Text>
        )}
      </View>

      {/* Submit button */}
      <TouchableOpacity
        style={[
          styles.submitButton,
          (!name || !email) && styles.submitButtonDisabled,
        ]}
        onPress={validateAndSubmit}
        // Accessibility props
        accessible={true}
        accessibilityRole="button"
        accessibilityLabel="Skicka formulär"
        accessibilityHint="Dubbeltryck för att skicka dina uppgifter"
        accessibilityState={{
          disabled: !name || !email,
        }}
        // Custom accessibility actions
        accessibilityActions={[
          { name: "activate", label: "Skicka formulär" },
        ]}
        onAccessibilityAction={(event) => {
          switch (event.nativeEvent.actionName) {
            case "activate":
              validateAndSubmit();
              break;
          }
        }}
      >
        <Text
          style={[
            styles.submitButtonText,
            (!name || !email) && styles.submitButtonTextDisabled,
          ]}
        >
          Skicka meddelande
        </Text>
      </TouchableOpacity>

      {/* Form status för skärmläsare */}
      <View
        accessible={true}
        accessibilityRole="status"
        accessibilityLiveRegion="polite"
        style={styles.hiddenStatus}
      >
        <Text>
          {Object.keys(errors).length > 0
            ? `${Object.keys(errors).length} fel i formuläret`
            : "Formuläret är korrekt ifyllt"}
        </Text>
      </View>
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: "#f5f5f5",
  },
  contentContainer: {
    padding: 20,
  },
  formTitle: {
    fontSize: 28,
    fontWeight: "bold",
    color: "#333",
    marginBottom: 10,
    textAlign: "center",
  },
  formDescription: {
    fontSize: 16,
    color: "#666",
    textAlign: "center",
    marginBottom: 30,
    lineHeight: 24,
  },
  inputGroup: {
    marginBottom: 20,
  },
  label: {
    fontSize: 16,
    fontWeight: "600",
    color: "#333",
    marginBottom: 8,
  },
  input: {
    borderWidth: 1,
    borderColor: "#ddd",
    borderRadius: 8,
    padding: 12,
    fontSize: 16,
    backgroundColor: "#fff",
    minHeight: 44, // Minimum touch target size
  },
  inputError: {
    borderColor: "#e74c3c",
    borderWidth: 2,
  },
  errorText: {
    color: "#e74c3c",
    fontSize: 14,
    marginTop: 5,
    marginLeft: 5,
  },
  submitButton: {
    backgroundColor: "#007AFF",
    borderRadius: 8,
    padding: 16,
    alignItems: "center",
    marginTop: 20,
    minHeight: 44,
  },
  submitButtonDisabled: {
    backgroundColor: "#ccc",
  },
  submitButtonText: {
    color: "#fff",
    fontSize: 18,
    fontWeight: "600",
  },
  submitButtonTextDisabled: {
    color: "#999",
  },
  hiddenStatus: {
    position: "absolute",
    left: -10000,
    width: 1,
    height: 1,
    overflow: "hidden",
  },
});

// Hjälp-funktioner
function validateEmail(email) {
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  return emailRegex.test(email);
}
```

---

### 42. Error Boundaries och Crash Handling

**Mål:** Implementera robust felhantering som förhindrar app-crashes.

**Instruktioner:**
Skapa en Error Boundary som:

- Fångar JavaScript-fel i komponenter
- Visar användarvänlig felskärm
- Loggar fel för debugging
- Tillåter användaren att återhämta sig från fel

<details>
  <summary>
    Hints
  </summary>
  <ul>
  <li>Error Boundaries måste vara class components</li>
  <li>Implementera `componentDidCatch` och `getDerivedStateFromError`</li>
  <li>Logga fel till crash reporting service</li>
  <li>Ge användaren möjlighet att försöka igen</li>
  </ul>
</details>

**Exempel Error Boundary:**

```javascript
import React from "react";

class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false, error: null, errorInfo: null };
  }

  static getDerivedStateFromError(error) {
    // Uppdatera state så nästa render visar fallback UI
    return { hasError: true };
  }

  componentDidCatch(error, errorInfo) {
    // Logga felet
    console.error("Error Boundary caught an error:", error, errorInfo);

    this.setState({
      error: error,
      errorInfo: errorInfo,
    });

    // Skicka till crash reporting service (t.ex. Sentry, Bugsnag)
    // crashReporting.recordError(error, errorInfo);
  }

  handleReset = () => {
    this.setState({ hasError: false, error: null, errorInfo: null });
  };

  render() {
    if (this.state.hasError) {
      return (
        <View style={styles.errorContainer}>
          <Text style={styles.errorTitle}>Något gick fel</Text>
          <Text style={styles.errorMessage}>
            Ett oväntat fel uppstod. Vi har loggat problemet och arbetar på en
            lösning.
          </Text>

          {__DEV__ && (
            <ScrollView style={styles.errorDetails}>
              <Text style={styles.errorDetailsTitle}>Teknisk information:</Text>
              <Text style={styles.errorDetailsText}>
                {this.state.error && this.state.error.toString()}
              </Text>
              <Text style={styles.errorDetailsText}>
                {this.state.errorInfo.componentStack}
              </Text>
            </ScrollView>
          )}

          <TouchableOpacity
            style={styles.retryButton}
            onPress={this.handleReset}
          >
            <Text style={styles.retryButtonText}>Försök igen</Text>
          </TouchableOpacity>
        </View>
      );
    }

    return this.props.children;
  }
}

// Användning - wrappa komponenter som kan krascha
function App() {
  return (
    <ErrorBoundary>
      <NavigationContainer>
        <MainNavigator />
      </NavigationContainer>
    </ErrorBoundary>
  );
}
```

---

## Sammansatt projekt - Komplett väderapp

**Mål:** Kombinera alla vecka 4-koncept i en professionell väderapp.

**Funktionalitet att implementera:**

- Säker API-integration med OpenWeatherMap
- Offline-support med intelligent cache
- Optimerad prestanda för snabb laddning
- Fullständig accessibility-support
- Robust felhantering
- Autentisering för personliga inställningar

**Tekniska krav:**

- React.memo för optimerade komponenter
- Custom hooks för API-logik
- Error boundaries för crash-skydd
- Cache-strategi för offline-användning
- Accessibility labels för alla interaktiva element
- Loading states och skeleton screens
- Pull-to-refresh funktionalitet

Detta projekt kommer att vara ditt portfolio-projekt som visar all kunskap från vecka 4!

---

## Felsökning och tips

**API-tips:**

- Använd alltid HTTPS för produktion
- Implementera request/response interceptors
- Sätt rimliga timeouts (5-10 sekunder)
- Hantera rate limiting från API:er

**Säkerhetstips:**

- Lagra aldrig API-nycklar i kod
- Använd environment variables
- Validera all användarinput
- Implementera proper session management

**Performance-tips:**

- Använd React DevTools Profiler
- Mät prestanda med React Native Performance Monitor
- Optimera bilder och assets
- Implementera lazy loading för stora komponenter

**Accessibility-tips:**

- Testa med skärmläsare (VoiceOver/TalkBack)
- Säkerställ minst 44x44pt touch targets
- Använd semantiska HTML-roller
- Testa med high contrast mode

**Nästa steg:**
Vecka 5 kommer fokusera på production deployment, AI-integration och slutprojekt - där du får använda allt du lärt dig!
