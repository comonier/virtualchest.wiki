# ⚙️ Configuration

VirtualChest is designed to be lightweight and highly customizable. All main settings are located in the `config.yml` file.

---

### 📄 config.yml Explained

```yaml
# VirtualChest Main Configuration

# Set the maximum number of chests a player can potentially have access to.
# Note: Players still need the specific permission node to open each ID.
max_chests_per_player: 54

# Plugin language core.
# Available options: "en" (English), "pt" (Portuguese).
language: "en"

# Database & Storage
# Files are saved in /data folder using Player UUIDs.
# We recommend keeping auto-save enabled for data persistence.
auto_save_interval_seconds: 300
