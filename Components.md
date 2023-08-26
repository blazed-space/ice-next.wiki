Each component is located within a directory (along with supporting resources) named after the component. The main component is exported from an index.tsx file.

## Data
All interfaces, enums, and local supporting data is placed in a "data.ts" file.

## Example Component
* /components/header
 * index.tsx
   ```tsx
    "use client"
    import { Logo } from './logo';
    export default function Header(){
      return (
       <Logo />
       <nav>
         ...
       </nav>
      );
    }
   ```


