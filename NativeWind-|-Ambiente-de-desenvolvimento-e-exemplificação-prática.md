# Introdução

NativeWind é uma biblioteca que combina o poder do Tailwind CSS com o React Native, oferecendo uma maneira de estilizar componentes nativos usando classes utilitárias, semelhantes às utilizadas no Tailwind para desenvolvimento web.

Ela traduz classes CSS em estilos que são aplicáveis em componentes React Native, permitindo que os desenvolvedores aproveitem a familiaridade do Tailwind para criar interfaces responsivas e consistentes em aplicações móveis. Isso reduz significativamente o esforço de escrever estilos manualmente, já que as classes oferecem soluções padronizadas e altamente reutilizáveis.

# Instalação e Configuração em Projetos Expo
## 1. Instalar o NativeWind

Instale o **NativeWind** e suas dependências (Tailwind CSS, react-native-reanimated e react-native-safe-area-context).

```cmd
npm install nativewind tailwindcss react-native-reanimated react-native-safe-area-context
```

## 2. Configurar Tailwind Css

Execute o comando `npx tailwindcss init` para criar o arquivo `tailwind.config.js`

Atualize o arquivo `tailwind.config.js` com o seguinte conteúdo:

```tailwind.config.js
/** @type {import('tailwindcss').Config} */
module.exports = {
  // NOTE: Update this to include the paths to all of your component files.
  content: ["./app/**/*.{js,jsx,ts,tsx}"],
  presets: [require("nativewind/preset")],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

Crie um arquivo CSS, como global.css, e adicione as diretivas do Tailwind CSS:
```global.css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

## 3. Adicionar o Babel Preset

Atualize o arquivo babel.config.js para incluir o preset do NativeWind. Se estiver utilizando o Expo SDK 50 ou superior, utilize a configuração abaixo:

```babel.config.js
module.exports = function (api) {
  api.cache(true);
  return {
    presets: [
      ["babel-preset-expo", { jsxImportSource: "nativewind" }],
      "nativewind/babel",
    ],
  };
};
```

## 4. Modificar o metro.config.js

Se o arquivo `metro.config.js` não existir no seu projeto, execute `npx expo customize metro.config.js` e então atualize o arquivo:

```metro.config.js
const { getDefaultConfig } = require("expo/metro-config");
const { withNativeWind } = require("nativewind/metro");

const config = getDefaultConfig(__dirname);

module.exports = withNativeWind(config, { input: "./global.css" });
```

## 5. Importar o arquivo CSS global

Por fim, importe o arquivo CSS global no seu layout base. Por exemplo, em `app/_layout.js`:

```app/_layout.js
import { Slot } from "expo-router";

// Import your global CSS file
import "../global.css";

export default Slot;
```