# Övningar - Vecka 1: Grunderna

## Introduktion

**Notera:** många övningar är stora och kan vara avancerade och svåra. Du rekommenderas att göra övningar du kan först och gå tillbaka till svårare övningar efteråt, om du har tid för det. Kom ihåg att inte spendera för mycket tid på övningar om du behöver prioritera inlämningsuppgifter.

Dessa övningar hjälper dig att komma igång med React Native och Expo. Fokusera på att förstå grundläggande koncept som komponenter, JSX och grundläggande styling.

### 1. Skapa projekt

**Mål:** Skapa ditt första React Native-projekt med Expo.

**Instruktioner:**
Skapa ett nytt React Native-projekt med Expo CLI:

```bash
npx create-expo-app my-app
cd my-app
```

<details>
  <summary>
    Hints
  </summary>
  <ul>
  <li>Se till att du har Node.js installerat först</li>
  <li>Välj ett enkelt projektnamn utan mellanslag eller specialtecken</li>
  </ul>
</details>

---

### 2. Öppna och starta projekt

**Mål:** Lära dig att starta utvecklingsservern och ansluta din mobil.

**Instruktioner:**
Kör `npx expo start` i terminalen och scanna QR-koden med Expo Go-appen eller kameran på din telefon.

<details>
  <summary>
    Hints
  </summary>
  <ul>
  <li>Ladda ner Expo Go från App Store (iOS) eller Google Play (Android)</li>
  <li>Se till att telefon och dator är på samma WiFi-nätverk</li>
  <li>Om QR-koden inte fungerar, tryck 's' i terminalen för att skicka via SMS eller email</li>
  <li>Tryck 'r' för att ladda om appen</li>
  </ul>
</details>

---

### 3. Gör en ändring

**Mål:** Förstå hot reload-funktionaliteten.

**Instruktioner:**
Öppna `App.js` i din editor och ändra texten i `<Text>` komponenten. Se hur appen uppdateras automatiskt på din telefon.

<details>
  <summary>
    Hints
  </summary>
  <ul>
  <li>Använd VS Code eller annan editor du är bekväm med</li>
  <li>Ändra bara texten inom `&lt;Text&gt;` tags först</li>
  <li>Notera hur snabbt ändringarna syns på telefonen</li>
  <li>Om appen inte uppdateras, skaka telefonen för att öppna utvecklarmenyn</li>
  </ul>
</details>

---

### 4. Skapa en enkel komponent

**Mål:** Förstå hur komponenter fungerar i React Native.

**Instruktioner:**
Lägg till denna kod i `App.js`:

```jsx
function MyComponent() {
  return <Text>Hej från en ny komponent!</Text>;
}
```

Använd sedan `<MyComponent />` inuti `App` komponenten.

<details>
  <summary>
    Hints
  </summary>
  <ul>
  <li>Lägg till komponenten ovanför `export default App;`</li>
  <li>Komponenter måste börja med stor bokstav</li>
  <li>Glöm inte att importera `Text` från 'react-native' om det inte redan är importerat</li>
  <li>Komponenter kan användas som HTML-taggar med `&lt;KomponentNamn /&gt;`</li>
  </ul>
</details>

---

## Grundläggande övningar

### 5. Skapa din egen komponent

**Mål:** Praktisera att skapa egna komponenter från scratch.

**Instruktioner:**
Skapa en komponent som visar `<Text>Jag älskar React Native!</Text>` och använd den i `App`.

<details>
  <summary>
    Hints
  </summary>
  <ul>
  <li>Välj ett beskrivande namn för komponenten, t.ex. `LoveMessage`</li>
  <li>Tänk på att funktionsnamnet och när du använder komponenten ska matcha</li>
  <li>Testa att skapa komponenten nedanför `App` komponenten också</li>
  </ul>
</details>

---

### 6. Använd View-komponenten

**Mål:** Lära dig använda View som container-komponent.

**Instruktioner:**
Skapa en komponent som innehåller flera `<Text>` element inslutna i en `<View>`. Lägg till grundläggande styling.

**Exempel struktur:**

```jsx
function MyCard() {
  return (
    <View style={{ padding: 20, backgroundColor: "#f0f0f0" }}>
      <Text>Rubrik</Text>
      <Text>Beskrivning</Text>
    </View>
  );
}
```

<details>
  <summary>
    Hints
  </summary>
  <ul>
  <li>View är som en `div` i HTML - en container för andra element</li>
  <li>Styling läggs till med `style` prop som tar ett objekt</li>
  <li>Prova olika backgroundColor, padding, margin värden</li>
  <li>Importera `View` från 'react-native'</li>
  </ul>
</details>

---

### 7. Katter eller hundar?

**Mål:** Använda villkorlig rendering och JavaScript-logik.

**Instruktioner:**
Skapa en komponent som slumpar ett tal och visar:

- "Jag gillar katter" om `talet < 0.5`
- "Jag gillar hundar" om `talet >= 0.5`

<details>
  <summary>
    Hints
  </summary>
  <ul>
  <li>Använd `Math.random()` för att generera slumptal</li>
  <li>Använd villkorlig rendering: `{condition ? 'Text A' : 'Text B'}`</li>
  <li>Alternativt använd if-statement före return</li>
  <li>Testa flera gånger genom att ladda om appen (skaka telefonen och tryck "Reload")</li>
  </ul>
</details>

---

### 8. Fixa alla fel

**Mål:** Lära dig identifiera och rätta vanliga fel.

**Instruktioner:**
Följande kod innehåller fel. Hitta och rätta dem:

```jsx
import React from "react";
import { Text, View } from "react-native";

function MyComponent() {
  return <Text>Hello World!</Text>;
}

function App() {
  return (
    <View>
      <MyCompnent />
    </View>
  );
}

export default App;
```

<details>
  <summary>
    Hints
  </summary>
  <ul>
  <li>Läs felmeddelandet noga i Expo-appen</li>
  <li>Titta på stavningen av komponentnamnet</li>
  <li>Red squiggly lines i din editor indikerar fel</li>
  <li>Komponenter måste ha exakt samma namn när de definieras och används</li>
  </ul>
</details>

---

### 9. Fixa alla fel

**Mål:** Förstå JSX-struktur och att element måste vara inslutna.

**Instruktioner:**
Rätta felen i denna kod:

```jsx
import React from 'react';
import { Text, View } from 'react-native';

function WelcomeButton() {
  return <Text>Välkommen</Text>;
}

function App() {
  return (
    <Text>Min app!</Text>
    <WelcomeButton/>
  );
}
```

<details>
  <summary>
    Hints
  </summary>
  <ul>
  <li>JSX kan bara returnera ett element på root-nivå</li>
  <li>Slut in flera element i en `&lt;View&gt;` eller React Fragment `<>`</li>
  <li>Tänk på att det här är JavaScript, inte HTML</li>
  </ul>
</details>

---

### 10. Variabler och JSX

**Mål:** Förstå hur JavaScript-variabler används i JSX.

**Instruktioner:**
Fixa felen:

```jsx
const appDescription = "Välkommen till min app.";

function App() {
  const appTitle = "Min första app!";
  return (
    <View>
      <Text>appTitle</Text>
      <Text>{appdescription}</Text>
    </View>
  );
}
```

<details>
  <summary>
    Hints
  </summary>
  <ul>
  <li>JavaScript-variabler i JSX måste vara inom måsvingar `{}`</li>
  <li>Kontrollera stavningen på variabelnamn (case-sensitive!)</li>
  <li>Variabler utan måsvingar behandlas som vanlig text</li>
  <li>`const` variabler kan användas från olika scope</li>
  </ul>
</details>

---

### 11. Grundläggande styling

**Mål:** Lära dig använda StyleSheet för professionell styling.

**Instruktioner:**
Skapa en komponent med en `View` som har blå bakgrund och centrerat innehåll. Använd `StyleSheet.create()`.

**Exempel:**

```jsx
import { StyleSheet } from "react-native";

const styles = StyleSheet.create({
  container: {
    backgroundColor: "blue",
    justifyContent: "center",
    alignItems: "center",
    height: 200,
  },
});
```

<details>
  <summary>
    Hints
  </summary>
  <ul>
  <li>`StyleSheet.create()` är det rekommenderade sättet att definiera stilar</li>
  <li>`justifyContent: 'center'` centrerar vertikalt</li>
  <li>`alignItems: 'center'` centrerar horisontellt</li>
  <li>Prova olika färger: 'blue', '#0000FF', 'rgb(0,0,255)'</li>
  </ul>
</details>

---

### 12. Lista med data

**Mål:** Använda JavaScript arrays och map() funktion för att rendera listor.

**Instruktioner:**
Visa följande städer i en lista med `map()`:

```jsx
const cities = ["Stockholm", "Göteborg", "Malmö", "Uppsala", "Linköping"];
```

<details>
  <summary>
    Hints
  </summary>
  <ul>
  <li>Använd `cities.map()` inom JSX måsvingar</li>
  <li>Varje element behöver en unik `key` prop</li>
  <li>Struktur: <code>{cities.map((city, index) => &lt;Text key={index}&gt;{city}&lt;/Text&gt;)}</code></li>
  <li>Slut in alla `Text` element i en `View`</li>
  </ul>
</details>

---

### 13. Button-interaktion

**Mål:** Förstå event handling och användarinteraktion.

**Instruktioner:**
Skapa en knapp som visar "Tryck mig!" och loggar ett meddelande till konsolen när den trycks.

<details>
  <summary>
    Hints
  </summary>
  <ul>
  <li>Importera `Button` från 'react-native'</li>
  <li>Använd `onPress` prop för att hantera klick</li>
  <li>`console.log()` syns i terminalen där Expo körs</li>
  <li>Button syntax: <code>&lt;Button title="Text" onPress={() =&gt; console.log('Klickad!')} /&gt;</code></li>
  </ul>
</details>

---

### 14. State med useState

**Mål:** Lära dig React state management basics.

**Instruktioner:**
Skapa en räknare som ökar med 1 varje gång en knapp trycks. Visa det aktuella värdet.

<details>
  <summary>
    Hints
  </summary>
  <ul>
  <li>Importera `useState` från 'react': `import React, { useState } from 'react';`</li>
  <li>Deklarera state: `const [count, setCount] = useState(0);`</li>
  <li>Uppdatera state: `setCount(count + 1)`</li>
  <li>Visa värde: `&lt;Text&gt;{count}&lt;/Text&gt;`</li>
  </ul>
</details>

**Exempel struktur:**

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  return (
    <View>
      <Text>Räknare: {count}</Text>
      <Button title="+" onPress={() => setCount(count + 1)} />
    </View>
  );
}
```

---

### 15. TextInput hantering

**Mål:** Förstå kontrollerade input-komponenter och state.

**Instruktioner:**
Skapa en `TextInput` och visa det användaren skriver i en `Text`-komponent nedanför.

<details>
  <summary>
    Hints
  </summary>
  <ul>
  <li>Importera `TextInput` från 'react-native'</li>
  <li>Använd `useState` för att hålla input-värdet</li>
  <li>`value` prop kopplar input till state</li>
  <li>`onChangeText` prop uppdaterar state när användaren skriver</li>
  <li>Lägg till `placeholder` för bättre UX</li>
  </ul>
</details>

**Exempel struktur:**

```jsx
const [text, setText] = useState('');

<TextInput
  value={text}
  onChangeText={setText}
  placeholder="Skriv något..."
/>
<Text>Du skrev: {text}</Text>
```

---

## Tips för alla övningar

**Debugging:**

- Använd `console.log()` för att debugga variabler
- Läs felmeddelanden noga
- Skaka telefonen för utvecklarmenyn
- Tryck "Reload" om något inte fungerar

**Kodstil:**

- Använd beskrivande komponentnamn
- Håll komponenter små och fokuserade
- Kommentera komplex logik
- Formatera koden snyggt (VS Code gör detta automatiskt)

**Nästa steg:**
När du känner dig bekväm med dessa övningar är du redo för Vecka 2 där vi fördjupar oss i styling, layout och navigation!
