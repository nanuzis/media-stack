# Media Stack Docker Setup

A complete Docker setup for Radarr, Sonarr, Prowlarr, qBittorrent, and FlareSolverr to manage your media library automatically.

## 📋 Prerequisites

- Docker Desktop with WSL2 enabled
- Windows 10/11
- At least 4GB RAM available for containers

## 🏗️ Architecture

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Prowlarr  │    │   Radarr    │    │   Sonarr    │
│  (Indexers) │◄──►│  (Movies)   │    │ (TV Shows)  │
└─────────────┘    └─────────────┘    └─────────────┘
       │                   │                   │
       │            ┌─────────────┐            │
       └───────────►│qBittorrent  │◄───────────┘
                    │ (Downloads) │
                    └─────────────┘
                           │
                  ┌─────────────┐
                  │FlareSolverr │
                  │(CF Bypass)  │
                  └─────────────┘
```

## 📁 Directory Structure

Create this folder structure on your drives:

### C Drive (Docker configs)
```
C:\
└── docker-projects\
    └── media-stack\
        ├── docker-compose.yml
        ├── prowlarr\
        ├── radarr\
        ├── sonarr\
        ├── qbittorrent\
        └── flaresolverr\
```

### D Drive (Media storage)
```
D:\
├── Media\
│   ├── Movies\
│   └── TV\
└── Downloads\
```

## 🚀 Quick Start

### Step 1: Create Project Directory

```powershell
# Create project directory on C drive
mkdir C:\docker-projects\media-stack
cd C:\docker-projects\media-stack

# Create config directories
mkdir prowlarr, radarr, sonarr, qbittorrent
```

### Step 2: Verify D Drive Structure

Make sure you have this structure on D drive:

```powershell
mkdir "D:\Media\Movies", "D:\Media\TV", "D:\Downloads"
```

### Step 3: Create Docker Compose File

Create `docker-compose.yml` in your project directory with the provided configuration.

### Step 4: Start the Containers

```powershell
# From C:\docker-projects\media-stack directory
docker-compose up -d
```

Wait for all containers to download and start (this may take a few minutes the first time).

### Step 5: Verify Containers Are Running

```powershell
docker-compose ps
```

You should see all 5 services running.

## ⚙️ Application Configuration

### 🔧 qBittorrent Setup
**URL:** http://localhost:8080

1. **Login:**
   - Username: `admin`
   - Password: `adminadmin`

2. **Change Password:**
   - Go to **Tools → Options**
   - Click **Web UI** tab
   - Change the password to something secure
   - Click **Save**

3. **Configure Download Paths:**
   - Still in **Tools → Options**
   - Click **Downloads** tab
   - Set **Default Save Path:** `/downloads`
   - **Optional:** Set **Keep incomplete torrents in:** `/downloads/incomplete`
   - Click **Save**

### 🔍 Prowlarr Setup
**URL:** http://localhost:9696

1. **Initial Setup:**
   - First time you visit, it will show a setup wizard
   - Set authentication if desired (recommended for security)
   - Click **Next** through the wizard

2. **Add Indexers:**
   - Click **Indexers** in the left menu
   - Click **Add Indexer** (+)
   - Add popular public trackers:
     - **YTS** (for movies)
     - **EZTV** (for TV shows)
     - **The Pirate Bay**
     - **1337x**
   - For each indexer, click **Test** then **Save**

3. **Configure FlareSolverr** (for protected sites):
   - When adding indexers like 1337x, look for FlareSolverr settings
   - Set FlareSolverr URL to: `http://flaresolverr:8191`

### 🎬 Radarr Setup
**URL:** http://localhost:7878

1. **Initial Setup:**
   - Go through the initial setup wizard
   - When asked about media management, click **Next**

2. **Add Root Folder:**
   - Go to **Settings → Media Management**
   - Click **Add Root Folder**
   - Enter: `/movies`
   - Click the checkmark to save

3. **Add Download Client:**
   - Go to **Settings → Download Clients**
   - Click **Add** (+) → **qBittorrent**
   - **Name:** `qBittorrent`
   - **Host:** `qbittorrent`
   - **Port:** `8080`
   - **Username:** `admin`
   - **Password:** (the password you set in qBittorrent)
   - **Category:** `radarr` (optional but recommended)
   - Click **Test** then **Save**

4. **Get API Key** (needed for Prowlarr):
   - Go to **Settings → General**
   - Copy the **API Key**

### 📺 Sonarr Setup
**URL:** http://localhost:8989

1. **Initial Setup:**
   - Similar to Radarr, go through the setup wizard

2. **Add Root Folder:**
   - Go to **Settings → Media Management**
   - Click **Add Root Folder**
   - Enter: `/tv`
   - Click the checkmark to save

3. **Add Download Client:**
   - Go to **Settings → Download Clients**
   - Click **Add** (+) → **qBittorrent**
   - **Name:** `qBittorrent`
   - **Host:** `qbittorrent`
   - **Port:** `8080`
   - **Username:** `admin`
   - **Password:** (your qBittorrent password)
   - **Category:** `sonarr` (optional but recommended)
   - Click **Test** then **Save**

### 📺 FlareSolverr Setup
**URL:** http://localhost:9696

In Prowlarr (http://localhost:9696)
Go to Indexers
Add or Edit an indexer that needs Cloudflare bypass (like 1337x)
In the indexer configuration page, look for:

FlareSolverr Tags field
Proxy settings section
FlareSolverr dropdown/field

Enter: http://flaresolverr:8191
Save the indexer

## 🔗 Connect Applications

### Connect Prowlarr to Radarr and Sonarr

Back in **Prowlarr** (http://localhost:9696):

1. **Add Radarr:**
   - Go to **Settings → Apps**
   - Click **Add** (+) → **Radarr**
   - **Name:** `Radarr`
   - **Sync Level:** `Full Sync`
   - **Server:** `http://radarr:7878`
   - **API Key:** (paste the API key from Radarr)
   - Click **Test** then **Save**

2. **Add Sonarr:**
   - Click **Add** (+) → **Sonarr**
   - **Name:** `Sonarr`
   - **Server:** `http://sonarr:8989`
   - **API Key:** (paste the API key from Sonarr)
   - Click **Test** then **Save**

3. **Sync Apps:**
   - Click **Sync App Indexers** button
   - This will add all your Prowlarr indexers to both Radarr and Sonarr

## 🧪 Test the Setup

### Add a Movie in Radarr:
- Go to **Movies → Add New**
- Search for a popular movie
- Add it and monitor it
- It should search automatically and send the download to qBittorrent

### Add a TV Show in Sonarr:
- Go to **Series → Add New**
- Search for a popular TV series
- Add it and monitor it

### Check Downloads:
- Check qBittorrent to see if downloads appear
- Check your `D:\Downloads` folder for actual files

## 🎯 Optional Advanced Configuration

### Quality Profiles (in both Radarr and Sonarr):
- Go to **Settings → Profiles**
- Customize quality preferences (1080p, 4K, etc.)

### Naming Convention:
- Go to **Settings → Media Management**
- Set up how you want files to be renamed and organized

## 🔧 Troubleshooting

### Check container logs:
```powershell
docker-compose logs radarr
docker-compose logs sonarr
docker-compose logs prowlarr
docker-compose logs qbittorrent
docker-compose logs flaresolverr
```

### Restart containers:
```powershell
docker-compose restart
```

### Check if containers can communicate:
```powershell
docker exec radarr ping qbittorrent
```

### Verify folder permissions:
```powershell
docker exec radarr ls -la /movies
docker exec sonarr ls -la /tv
```

### Common Issues:

| Issue | Solution |
|-------|----------|
| Can't access web interfaces | Check if containers are running with `docker-compose ps` |
| Download client connection failed | Verify qBittorrent credentials and that it's accessible |
| Files not moving to media folders | Check root folder paths and download client categories |
| Indexers not working | Verify FlareSolverr is running for protected sites like 1337x |
| FlareSolverr not connecting | Check logs: `docker-compose logs flaresolverr` |
| Protected indexers failing | Configure FlareSolverr per-indexer or using tags system |
| Permission denied errors | Ensure Docker Desktop can access D: drive |

## 📊 Access URLs

| Service | URL | Purpose |
|---------|-----|---------|
| Prowlarr | http://localhost:9696 | Indexer management |
| Radarr | http://localhost:7878 | Movie management |
| Sonarr | http://localhost:8989 | TV show management |
| qBittorrent | http://localhost:8080 | Torrent client |
| FlareSolverr | http://localhost:8191 | Cloudflare bypass |

## 🛡️ Security Notes

- Change default qBittorrent password immediately
- Consider enabling authentication in Prowlarr, Radarr, and Sonarr
- Only expose necessary ports to your local network
- Regularly update container images for security patches

## 📝 License

This setup guide is provided as-is for educational purposes. Ensure you comply with your local laws regarding content downloading.
