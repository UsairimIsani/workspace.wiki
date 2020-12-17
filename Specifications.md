# Specifications

---
### Assignment Category `general`

- `normal`
- `work`
- `temp`
- `secure`
- `track`

### Assignment Category `file`

- `sensitive`
- `aud` // Auto Destruct

--- 
### Assignment Category `folder`
- `backup`

---

#### Tasks for Assignment Type


##### `security`
- Encrypt with Private Key.
- Change User privileges.
- No execute.

#### `track` Tasks
##### 

### Features

- [ ] Create a `ssh` key for encrypting `secure` files or folders.  
- [ ] Setup folder and config files for different purposes and assign appropriate `category`.
- [ ] A file watcher that detects changes. i.e addition or deletion of files from the folder that are assigned `track`.