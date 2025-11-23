# 📘 2.4 Creating, Moving and Deleting Files (weight: 2)

### 🔎 **Description**
Working with files/directories in your home directory: creation, movement, deletion, and basic pattern matching.

---

## 🧠 Key Knowledge Notes

### 📁 Files and Directories  
- Linux treats *everything* as a file (text files, directories, devices).  
- Use simple commands to create, copy, move, and delete.  
- Always verify locations with `pwd` before modifying anything.

### 🔤 Case Sensitivity  
- `File.txt` ≠ `file.txt` ≠ `FILE.txt`  
- Commands work differently depending on capitalization.  
- Be careful when matching or deleting.

### ⭐ Simple Globbing  
- Globbing = wildcard file matching.  
- Common patterns:  
  - `*` → matches **anything**  
  - `?` → matches **one character**  
  - `file*.txt` → files starting with “file”  
  - `*.log` → all `.log` files  

---

## 🧷 Required Terms & Utilities (in order)

### **mv**
- Move or rename files.  
  - `mv oldname.txt newname.txt`  
  - `mv file.txt ~/Documents/`

### **cp**
- Copy files or directories.  
  - `cp notes.txt copy.txt`  
  - `cp -r dir1 dir2`

### **rm**
- Remove files. **⚠️ Permanent.**  
  - `rm file.txt`  
  - `rm -r directory/` (recursive delete)

### **touch**
- Create empty files or update timestamps.  
  - `touch newfile.txt`

### **mkdir**
- Create a directory.  
  - `mkdir projects`

### **rmdir**
- Remove *empty* directories.  
  - `rmdir oldfolder`

---

## 🛠️ Mini Examples (exam-focused)

- Create files: `touch f1 f2 f3`  
- Create nested directories: `mkdir -p stuff/more`  
- Move file to directory: `mv f1 stuff/`  
- Copy folder: `cp -r stuff/ backup/`  
- Delete files with a pattern: `rm f*`  
- Remove empty folder: `rmdir emptydir`

---

## 📝 Light Practice Guidance (minimal labbing)
- Practice file creation and deletion inside your home folder (`~/`).  
- Use `ls` before/after each change to observe results.  
- Test globbing: create multiple files (`touch a1 a2 a3`) and delete with `rm a*`.  
- Rename files using `mv old new`.  
- Create/delete directories with `mkdir` and `rmdir`.

