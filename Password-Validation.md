# Password Validation 🔐

A simple pseudocode program that validates passwords based on the following rules:

- At least **2 lowercase letters**
- At least **2 uppercase letters**
- At least **3 digits**
- **Alphanumeric characters only** (no special characters)

If all conditions are met, the program outputs:  
`Your password is valid.`  
Otherwise:  
`Your password is invalid.`

---

## 📋 Example Tests

### ✅ Valid
- `ABab123` → Valid (minimum requirements met)  
- `Hello123WORLD` → Valid  
- `aaaaaaaa11111BBBBBB` → Valid  

### ❌ Invalid
- `ABa12` → Invalid (only 1 lowercase)  
- `Aabc123` → Invalid (only 1 uppercase)  
- `ABab12` → Invalid (only 2 numbers)  
- `ABab123!` → Invalid (symbol `!`)  
- `` (empty password) → Invalid  

---

## ⚡ How it works
- Uses **string manipulation** (`MID`, `LENGTH`) to analyze each character.  
- Counts uppercase, lowercase, and numeric characters separately.  
- Applies **Boolean logic** (`Flag`) to instantly reject non-alphanumeric input.  
- Uses **selection** (`IF...ELSE`) and **iteration** (`FOR loop`) to validate input systematically.  
- Demonstrates core programming concepts: **string handling, loops, conditionals, validation rules**.  

---

Made for fun learning! 😊
