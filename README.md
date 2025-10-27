
## 🧭 How to Generate JavaDoc
### Option 1 — IntelliJ IDEA
1. Go to **Tools → Generate JavaDoc...**
2. Choose your source file(s) (e.g., `FalloutInventory.java`)
3. Set the **output directory** (e.g., `out/javadoc`)
4. Click **OK**
5. Open `index.html` in your output folder to view the documentation

### Option 2 — Command Line
Run this in your project directory:
```bash
javadoc -d javadoc FalloutInventory.java
