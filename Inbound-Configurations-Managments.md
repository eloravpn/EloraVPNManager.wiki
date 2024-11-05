# Understanding Inbound Configurations

## What are Inbound Configs?
Inbound Configs are expanded versions of your basic inbounds that allow you to create multiple connection points with different settings for each location. Think of them as customized access points that give you more flexibility in how you connect to your VPN services.

## Key Benefits

### 1. Multiple Connection Options
* Use different ports for the same service
* Connect through various domains
* Choose different security settings
* Access the same service through multiple locations

### 2. Location Flexibility
* Connect through different entry points in the same zone
* Switch between multiple servers seamlessly
* Choose the best connection for your needs
* Backup options if one connection is slow

### 3. Customized Access
* Different security levels for different needs
* Various network protocols
* Custom paths and SNI settings
* Specialized configurations for specific uses

## How to Use Inbound Configs

### Creating a New Config

1. Click the **CREATE** button in the Inbound Configs section
2. Fill in the basic information:
   * Remark (name for your config)
   * Port number
   * Domain
   * Request Host

3. Configure advanced settings:
   * SNI settings
   * Security type (TLS recommended)
   * Network protocol
   * Path settings

4. Additional Options:
   * Enable/Disable the config
   * Set as development config
   * Choose fingerprint type
   * Select network settings

### Managing Your Configs

#### View Options
* See all configs in the list view
* Filter by active status
* Search by name or domain
* Sort by different criteria

#### Actions Available
* Enable/Disable configs
* Edit existing configs
* Clone configs
* Delete unused configs

## Best Use Cases

### 1. Multiple Location Access
* Create different configs for various locations
* Use different ports for better connectivity
* Switch between servers in the same zone
* Optimize for different networks

### 2. Backup Connections
* Set up alternative access points
* Have backup ports ready
* Use different domains as fallback
* Ensure continuous access

### 3. Optimized Performance
* Use different ports for better speed
* Choose closer servers
* Configure optimal security settings
* Select best protocols for your needs

## Understanding Settings

### Basic Settings

| Setting | Purpose | Example |
|---------|----------|---------|
| Remark | Identify your config | "Germany-Frankfurt-443" |
| Port | Connection port | "443" |
| Domain | Access domain | "de.example.com" |
| Address | Server address | "162.44.132.10" |

### Advanced Settings

#### Security Options
* TLS (recommended)
* Reality
* None (not recommended)

#### Network Types
* Websocket
* TCP
* GRPC

#### Fingerprint Options
* Chrome
* Firefox
* None

## Tips for Users

### Getting the Best Performance
1. Choose the closest server location
2. Use recommended security settings
3. Test different ports for best speed
4. Keep multiple configs ready

### Subscription Usage
* Only active configs appear in subscription URLs
* Use subscription links in your VPN clients
* Regular updates sync automatically
* Choose the best config for your location

### Troubleshooting Tips

#### Slow Connection?
1. Try a different port
2. Switch to another server
3. Use alternative protocols
4. Check your security settings

#### Connection Issues?
1. Verify the config is enabled
2. Try a different domain
3. Switch security settings
4. Use backup configs

## Configuration Examples

### Standard Setup
```plaintext
Remark: Frankfurt-Main
Port: 443
Security: TLS
Network: Websocket
```

### Backup Setup
```plaintext
Remark: Frankfurt-Backup
Port: 8443
Security: TLS
Network: TCP
```

## Maintenance Tips

### Regular Checks
- [ ] Test all active configs
- [ ] Remove unused configs
- [ ] Update security settings
- [ ] Verify backup options

### Best Practices
1. Keep configs organized
2. Use clear naming conventions
3. Maintain backup options
4. Regular testing

## Zone Management

### Understanding Zones
* Each zone can have multiple configs
* Different locations within zones
* Various connection options
* Backup servers per zone

### Zone Strategy
1. Set up primary configs
2. Create backup options
3. Use different ports
4. Maintain multiple domains

---

## Quick Tips

### For Better Performance
* Use recommended ports
* Choose closest locations
* Enable optimal security
* Keep configs updated

### For Better Reliability
* Set up backup configs
* Use multiple domains
* Have alternative ports
* Enable development options when testing