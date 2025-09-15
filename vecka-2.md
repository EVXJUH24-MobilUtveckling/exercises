# Övningar - Vecka 2: Styling och Navigation

## Mål för veckan

Den här veckan fokuserar vi på att skapa snygga, responsiva användargränssnitt och implementera navigation mellan skärmar. Du kommer lära dig Flexbox-layout, avancerad styling och React Navigation.

---

### 16. Flexbox layout - Grunderna

**Mål:** Förstå Flexbox-koncepten för layout i React Native.

**Instruktioner:**
Skapa en layout med tre färgade boxar som är arrangerade:

- Tre boxar i rad (horisontellt)
- Samma bredd på alla boxar
- Olika bakgrundsfärger

**Exempel struktur:**

```jsx
<View style={styles.container}>
  <View style={styles.box1} />
  <View style={styles.box2} />
  <View style={styles.box3} />
</View>;
```

<details>
  <summary>
    Hints
  </summary>
  <ul>
  <li>`flexDirection: 'row'` för horisontell layout (default är 'column')</li>
  <li>`flex: 1` gör att alla boxar tar lika mycket plats</li>
  <li>Sätt `height: 100` på boxarna för att se dem</li>
  <li>Prova färger som '#ff6b6b', '#4ecdc4', '#45b7d1'</li>
  <li>Använd `justifyContent: 'space-between'` för mellanrum</li>
  </ul>
</details>

---

### 17. Flexbox layout - Komplex

**Mål:** Skapa mer avancerade layouts med nästlade Flexbox.

**Instruktioner:**
Skapa en layout med:

- En header (blå, fast höjd 80px)
- En huvudsektion med två kolumner (flex: 1)
- En footer (grön, fast höjd 60px)

<details>
  <summary>
    Hints
  </summary>
  <ul>
  <li>Använd nästlade Views med olika flexDirection</li>
  <li>`flex: 1` gör att huvudsektionen tar upp resterande plats</li>
  <li>Fast höjd: `height: 80`</li>
  <li>Två kolumner: sätt `flexDirection: 'row'` på huvudsektionen</li>
  <li>Ge varje kolumn `flex: 1` för lika bredd</li>
  </ul>
</details>

---

### 18. Responsiv design

**Mål:** Anpassa layout baserat på skärmstorlek.

**Instruktioner:**
Skapa en komponent som visar olika antal kolumner baserat på skärmbredd:

- Smal skärm (< 400px): 2 kolumner
- Bred skärm (≥ 400px): 3 kolumner

<details>
  <summary>
    Hints
  </summary>
  <ul>
  <li>Importera `Dimensions` från 'react-native'</li>
  <li>Hämta skärmbredd: `const { width } = Dimensions.get('window')`</li>
  <li>Använd villkorlig logik: `const columns = width < 400 ? 2 : 3`</li>
  <li>Beräkna box-bredd: `width / columns - margin`</li>
  <li>Använd `flexWrap: 'wrap'` för att få boxar att "wrappa"</li>
  </ul>
</details>

**Exempel:**

```jsx
import { Dimensions } from "react-native";

function ResponsiveGrid() {
  const { width } = Dimensions.get("window");
  const columns = width < 400 ? 2 : 3;
  const boxWidth = (width - 40) / columns - 10; // 40px margin, 10px gap

  return (
    <View style={styles.container}>
      {/* Rendera boxar med beräknad bredd */}
    </View>
  );
}
```

---

### 19. Styled components - Card komponent

**Mål:** Skapa återanvändbara, snyggt stylede komponenter.

**Instruktioner:**
Skapa en återanvändbar `Card` komponent med:

- Rundade hörn (borderRadius)
- Skugga (shadow på iOS, elevation på Android)
- Padding
- Bakgrundsfärg som kan skickas som prop

<details>
  <summary>
    Hints
  </summary>
  <ul>
  <li>Använd `Platform.select()` för plattformsspecifika skuggor</li>
  <li>iOS skugga: `shadowColor, shadowOffset, shadowOpacity, shadowRadius`</li>
  <li>Android skugga: `elevation`</li>
  <li>Props syntax: `function Card({ backgroundColor = '#fff', children })`</li>
  <li>Kombinera stilar: `style={[styles.card, { backgroundColor }]}`</li>
  </ul>
</details>

**Exempel användning:**

```jsx
<Card backgroundColor="#e8f4f8">
  <Text>Innehåll i kortet</Text>
</Card>;
```

---

### 20. Navigation setup - Stack Navigator

**Mål:** Implementera grundläggande navigation mellan skärmar.

**Instruktioner:**

1. Installera React Navigation:

```bash
npm install @react-navigation/native @react-navigation/native-stack
npx expo install react-native-screens react-native-safe-area-context
```

2. Skapa en Stack Navigator med två skärmar: "Hem" och "Profil"

- Importera nödvändiga komponenter:

```jsx
import { NavigationContainer } from "@react-navigation/native";
import { createNativeStackNavigator } from "@react-navigation/native-stack";
```

- Skapa stack: `const Stack = createNativeStackNavigator();`
- Wrappa hela appen i `NavigationContainer`
- Varje skärm ska vara en separat komponent
- Navigera med: `navigation.navigate('ScreenName')`

**Exempel struktur:**

```jsx
function HomeScreen({ navigation }) {
  return (
    <View>
      <Text>Hemskärm</Text>
      <Button
        title="Gå till Profil"
        onPress={() => navigation.navigate("Profile")}
      />
    </View>
  );
}
```

---

### 21. Navigation med parametrar

**Mål:** Skicka data mellan skärmar via navigation parametrar.

**Instruktioner:**
Utöka navigationslösningen så att "Profil"-skärmen tar emot ett namn som parameter och visar "Hej, [namn]!".

<details>
  <summary>
    Hints
  </summary>
  <ul>
  <li>Skicka parametrar: `navigation.navigate('Profile', { name: 'Anna' })`</li>
  <li>Ta emot parametrar: `const { name } = route.params;`</li>
  <li>Hantera saknade parametrar: `const name = route.params?.name || 'Okänd';`</li>
  <li>route prop kommer automatiskt till alla screen-komponenter</li>
  </ul>
</details>

**Exempel:**

```jsx
// Skicka parameter
<Button
  title="Gå till Profil"
  onPress={() => navigation.navigate("Profile", { name: "Anna Andersson" })}
/>;

// Ta emot parameter
function ProfileScreen({ route }) {
  const { name } = route.params;
  return <Text>Hej, {name}!</Text>;
}
```

---

### 22. Tab Navigation

**Mål:** Implementera bottom tab navigation med ikoner.

**Instruktioner:**

1. Installera tab navigator:

```bash
npm install @react-navigation/bottom-tabs
```

2. Skapa en Bottom Tab Navigator med tre tabs: Hem, Sök, och Profil

- Importera: `import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';`
- Skapa tabs: `const Tab = createBottomTabNavigator();`
- Använd Expo ikoner: `import { Ionicons } from '@expo/vector-icons';`
- Konfigurera ikoner i `screenOptions`:

```jsx
screenOptions={({ route }) => ({
  tabBarIcon: ({ focused, color, size }) => {
    let iconName = route.name === 'Home' ? 'home' : 'person';
    return <Ionicons name={iconName} size={size} color={color} />;
  },
})}
```

---

### 23. Lista med navigation

**Mål:** Skapa en klickbar lista som navigerar till detaljsidor.

**Instruktioner:**
Skapa en lista med användare där varje användare kan klickas för att navigera till en detaljsida som visar mer information.

**Data att använda:**

```jsx
const users = [
  {
    id: 1,
    name: "Anna Andersson",
    email: "anna@example.com",
    city: "Stockholm",
  },
  { id: 2, name: "Erik Nilsson", email: "erik@example.com", city: "Göteborg" },
  { id: 3, name: "Maria Svensson", email: "maria@example.com", city: "Malmö" },
];
```

- Använd `FlatList` för bättre prestanda än `.map()`
- Gör varje list-item klickbar med `TouchableOpacity`
- Skicka hela user-objektet som parameter: `{ user: item }`
- Importera `TouchableOpacity` och `FlatList` från 'react-native'

**Exempel list item:**

```jsx
const renderUser = ({ item }) => (
  <TouchableOpacity
    style={styles.userItem}
    onPress={() => navigation.navigate("UserDetails", { user: item })}
  >
    <Text style={styles.userName}>{item.name}</Text>
    <Text style={styles.userEmail}>{item.email}</Text>
  </TouchableOpacity>
);
```

---

### 24. Animerad komponent

**Mål:** Lägg till enkel animation för bättre användarupplevelse.

**Instruktioner:**
Skapa en komponent som fader in när den visas, med hjälp av `Animated` API.

<details>
  <summary>
    Hints
  </summary>
  <ul>
  <li>Importera `Animated` från 'react-native'</li>
  <li>Skapa animated value: `const fadeAnim = useRef(new Animated.Value(0)).current;`</li>
  <li>Använd `useEffect` för att starta animationen</li>
  <li>`Animated.timing()` för att animera värdet</li>
  <li>Använd `Animated.View` istället för vanlig `View`</li>
  </ul>
</details>

**Exempel:**

```jsx
import { useEffect, useRef } from "react";
import { Animated } from "react-native";

function FadeInView({ children }) {
  const fadeAnim = useRef(new Animated.Value(0)).current;

  useEffect(() => {
    Animated.timing(fadeAnim, {
      toValue: 1,
      duration: 2000,
      useNativeDriver: true,
    }).start();
  }, [fadeAnim]);

  return (
    <Animated.View style={{ opacity: fadeAnim }}>
      {children}
    </Animated.View>
  );
}
```

---

### 25. Custom styling hook

**Mål:** Skapa återanvändbar styling-logik.

**Instruktioner:**
Skapa en custom hook som returnerar olika teman (ljust/mörkt) som kan användas i olika komponenter.

<details>
  <summary>
    Hints
  </summary>
  <ul>
  <li>Custom hooks börjar med "use"</li>
  <li>Returnera ett objekt med stilar</li>
  <li>Använd `useState` för att växla mellan teman</li>
  <li>Inkludera både färger och spacing</li>
  </ul>
</details>

**Exempel:**

```jsx
function useTheme() {
  const [isDark, setIsDark] = useState(false);

  const theme = {
    colors: {
      background: isDark ? "#333" : "#fff",
      text: isDark ? "#fff" : "#333",
      primary: "#007AFF",
    },
    spacing: {
      small: 8,
      medium: 16,
      large: 24,
    },
    toggleTheme: () => setIsDark(!isDark),
  };

  return theme;
}

// Användning:
function MyComponent() {
  const theme = useTheme();
  return (
    <View style={{ backgroundColor: theme.colors.background }}>
      <Text style={{ color: theme.colors.text }}>Hello!</Text>
    </View>
  );
}
```

---

### 26. Image gallery

**Mål:** Skapa ett bildgalleri med responsiv grid-layout.

**Instruktioner:**
Skapa ett bildgalleri som visar bilder i ett rutnät som anpassar sig efter skärmstorlek.

**Bilddata att använda:**

```jsx
const images = [
  "https://picsum.photos/200/200?random=1",
  "https://picsum.photos/200/200?random=2",
  "https://picsum.photos/200/200?random=3",
  "https://picsum.photos/200/200?random=4",
  "https://picsum.photos/200/200?random=5",
  "https://picsum.photos/200/200?random=6",
];
```

<details>
  <summary>
    Hints
  </summary>
  <ul>
  <li>Använd `Dimensions` för att beräkna bildstorlek</li>
  <li>`numColumns` prop i FlatList för grid-layout</li>
  <li>Sätt fast `aspectRatio: 1` för fyrkantiga bilder</li>
  <li>Lägg till marginal mellan bilderna</li>
  <li>Hantera loading state för bilder</li>
  </ul>
</details>

---

## Felsökning och tips

**Vanliga navigation-fel:**

- Glöm inte `NavigationContainer` runt hela appen
- Kontrollera att alla screen-komponenter tar emot `navigation` prop
- Navigation parametrar måste vara serializable (inga funktioner)

**Styling-tips:**

- Använd `StyleSheet.create()` för bättre prestanda
- Kombinera stilar med array-syntax: `[style1, style2]`
- Debug layout med `backgroundColor` för att se element-gränser
- Använd `flex: 1` för att fylla tillgänglig plats

**Performance-tips:**

- Använd `FlatList` för långa listor
- Undvik inline-stilar i render-metoder
- `getItemLayout` kan förbättra FlatList-prestanda för fasta höjder

**Nästa steg:**
När du behärskar styling och navigation är du redo för Vecka 3 där vi utforskar plattformsspecifika funktioner och enhetsintegration!
