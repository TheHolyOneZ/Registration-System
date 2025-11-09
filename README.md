# Registration-System
A professional user registration and project management system with automatic private channel creation, webhook integration, and comprehensive administrative controls.
> 💡 **Built for the Zygnal Ecosystem — to download and use this extension, you must be part of the Zygnal Ecosystem.**  
> This extension (cog) is part of the **Zygnal Ecosystem** and is only available through its supported platforms.  
> You can use it with:  
> - The **[Discord Bot Framework](https://github.com/TheHolyOneZ/discord-bot-framework)** — ideal for developers who want full control and flexibility *(includes an integrated extension marketplace)*, or  
> - The **[ZygnalBot](https://zygnalbot.de)** — a prebuilt, plug-and-play Discord bot *(also includes an integrated extension marketplace)*.  
>
> Browse and install extensions at [zygnalbot.com/extension](https://zygnalbot.com/extension).  
> For help or community discussions, join us on Discord: [discord.gg/sgZnXca5ts](https://discord.gg/sgZnXca5ts)
# Registration System Extension for ZygnalBot

A professional user registration and project management system with automatic private channel creation, webhook integration, and comprehensive administrative controls.

## 🌟 Features

- **Professional Registration Forms**: Interactive modal forms with validation
- **Automatic Private Channel Creation**: Each user gets their own project channel
- **Admin-Only Channel Access**: Administrators automatically get access to all project channels
- **Webhook Integration**: Real-time notifications with direct channel links
- **Customizable Embeds**: Full customization with variables and templates
- **Registration Cooldown System**: Prevent spam with configurable cooldowns
- **Persistent Button Views**: Registration panels survive bot restarts
- **Comprehensive Statistics**: Detailed analytics and reporting
- **Easy Setup Wizard**: Interactive setup process
- **Channel Management Tools**: Bulk cleanup and management utilities

## 📋 Commands Overview

### Main Command Group
- **Base Command**: `!register` or `!reg`
- **Aliases**: `reg` (shorthand)

### 🛠️ Setup Commands

| Command | Description | Usage |
|---------|-------------|-------|
| `!register setup` | Interactive setup wizard | `!register setup` |
| `!register panel` | Create registration panel | `!register panel` |
| `!register webhook <url>` | Set webhook URL | `!register webhook https://...` |
| `!register settings` | View current settings | `!register settings` |

### ⚙️ Configuration Commands

| Command | Description | Usage |
|---------|-------------|-------|
| `!register cooldown <hours>` | Set registration cooldown | `!register cooldown 24` |
| `!register customize` | View customization options | `!register customize` |
| `!register test` | Test webhook connection | `!register test` |
| `!register stats` | View registration statistics | `!register stats` |

### 🎨 Embed Customization

| Command | Description | Usage |
|---------|-------------|-------|
| `!register title <title>` | Set embed title | `!register title Project Registration` |
| `!register description <text>` | Set embed description | `!register description Welcome to our system` |
| `!register color <hex>` | Set embed color | `!register color #FF0000` |
| `!register footer <text>` | Set embed footer | `!register footer Click to register!` |

### 🧹 Management Commands

| Command | Description | Usage |
|---------|-------------|-------|
| `!register clear` | Clear registration data | `!register clear` |
| `!register cleanup` | Delete all project channels | `!register cleanup` |

## 🎯 Registration Process

### User Experience
1. **Click Register Button**: Users click the "📝 Register Now" button
2. **Fill Registration Form**: Modal form with:
   - Full Name (required, max 100 characters)
   - Project Name (required, max 150 characters)  
   - Project Description (optional, max 1000 characters)
3. **Instant Channel Creation**: Private channel created automatically
4. **Welcome Message**: Detailed welcome message in their new channel

### What Users Get
- **Private Project Channel**: `📋-username-projectname`
- **File Upload Access**: Can upload documentation, code, assets
- **Direct Admin Communication**: Administrators automatically have access
- **Project Tracking**: Organized project management

## 🏗️ Channel System

### Automatic Channel Creation
- **Category**: Channels created under "📁 Project Channels" category
- **Naming Convention**: `📋-username-projectname` (sanitized, max 50 chars)
- **Privacy**: Only user and administrators can access
- **Permissions**: Full access for user, admin controls for administrators

### Channel Features
- **File Uploads**: Users can upload any project-related files
- **Message History**: Full conversation history preserved
- **Admin Oversight**: All administrators can monitor and assist
- **Topic Setting**: Channel topic includes user and project information

## 🔧 Setup Process

### Quick Setup Wizard
Run `!register setup` for guided configuration:

1. **Webhook Configuration**: 
   - Provide webhook URL for notifications
   - Automatic webhook testing
   - Error handling and validation

2. **Cooldown Settings**:
   - Set hours between registrations (0 = no cooldown)
   - Prevents spam registrations
   - Per-user tracking

3. **Embed Customization**:
   - Default professional template applied
   - Customizable title, description, colors
   - Variable support for dynamic content

### Manual Configuration
Configure individual components:
```
!register webhook https://discord.com/api/webhooks/...
!register cooldown 24
!register title "📋 Project Registration"
```

## 🎨 Embed Customization

### Available Variables
Use these variables in your custom templates:

| Variable | Description |
|----------|-------------|
| `{server}` | Server name |
| `{user}` | User mention |
| `{member_count}` | Total server members |
| `{bot_name}` | Bot's display name |

### Color Formats
Support for multiple color formats:
- Hex with hash: `#FF0000`
- Hex without hash: `FF0000`
- Hex with 0x: `0xFF0000`

### Default Template
```
Title: "📋 Project Registration"
Description: "For organizational purposes, please use the button below to register and get a private channel to upload files, docs, and readmes.

**What you'll get:**
• Private project channel
• File upload access  
• Direct communication with administrators
• Project tracking and updates"
Color: Blue (#3498DB)
Footer: "Click the button below to get started!"
```

## 📊 Webhook Integration

### Notification Content
Webhook notifications include:

**User Information**:
- Discord user mention and username
- User ID and account creation date
- User avatar thumbnail

**Project Details**:
- Full name provided
- Project name and description
- Registration timestamp

**Channel Information**:
- Direct link to created private channel
- Clickable channel mention
- Server information and member count

**Administrative Data**:
- Server name and member count
- Registration statistics
- Direct channel access links

### Webhook Format
```json
{
  "embeds": [{
    "title": "📋 New Registration Submitted",
    "description": "A new user has registered and received their private project channel!",
    "color": 3447003,
    "fields": [
      {"name": "👤 Discord User", "value": "@username (username)"},
      {"name": "📝 Full Name", "value": "John Doe"},
      {"name": "📁 Project Name", "value": "My Awesome Project"},
      {"name": "🔗 Private Channel", "value": "#channel-link"}
    ],
    "thumbnail": {"url": "user_avatar_url"},
    "timestamp": "2025-01-XX",
    "footer": {"text": "Made by TheHolyOneZ • Registration System"}
  }]
}
```

## ⏰ Cooldown System

### How It Works
- **Per-User Tracking**: Each user has individual cooldown timer
- **Configurable Duration**: Set cooldown in hours (0 = disabled)
- **Persistent Storage**: Cooldowns survive bot restarts
- **Clear Messaging**: Users informed of remaining cooldown time

### Cooldown Management
```
!register cooldown 0     # Disable cooldown
!register cooldown 24    # 24-hour cooldown
!register cooldown 168   # 1-week cooldown
```

### Bypass Cooldown
- **Administrators**: Can always register regardless of cooldown
- **Manual Clear**: Use `!register clear` to reset all cooldowns

## 📈 Statistics & Analytics

### Available Statistics
View with `!register stats`:

**Registration Metrics**:
- Total registrations
- Registrations in last 24 hours
- Registration trends

**System Status**:
- Webhook configuration status
- Cooldown settings
- Setup completion status

**Channel Information**:
- Number of active project channels
- Channel creation success rate
- System health status

**Feature Status**:
- Private channel creation: ✅ Active
- Admin notifications: ✅ Active  
- Direct channel links: ✅ Active

## 🛡️ Security Features

### Input Validation
- **Length Limits**: Enforced on all form fields
- **Content Sanitization**: Removes harmful content
- **Required Fields**: Validation for mandatory information
- **Character Limits**: Prevents abuse with reasonable limits

### Permission System
- **Administrator Only**: Setup and configuration commands
- **User Registration**: Open to all server members
- **Channel Privacy**: Strict permission controls
- **Webhook Security**: Secure webhook URL handling

### Error Handling
- **Graceful Failures**: User-friendly error messages
- **Logging**: Comprehensive error logging
- **Recovery**: Automatic retry mechanisms
- **Validation**: Pre-validation of all inputs

## 🧹 Management Tools

### Data Management
```
!register clear     # Clear all registration data
!register cleanup   # Delete all project channels
```

### Channel Cleanup
- **Bulk Deletion**: Remove all project channels at once
- **Confirmation Required**: Safety confirmation before deletion
- **Selective Cleanup**: Target specific channels if needed
- **Backup Reminder**: Warns about permanent data loss

### Configuration Reset
- **Selective Reset**: Reset specific settings
- **Full Reset**: Complete system reset
- **Backup Export**: Export settings before reset

## 📁 File Structure

### Configuration Storage
```
data/
└── registration_config.json
    ├── guild_configurations
    ├── last_registrations  
    ├── embed_settings
    └── webhook_urls
```

### Data Format
```json
{
  "guild_id": {
    "webhook_url": "https://...",
    "cooldown_hours": 24,
    "embed_settings": {
      "title": "Custom Title",
      "description": "Custom Description", 
      "color": 3447003,
      "footer": "Custom Footer"
    },
    "last_registrations": {
      "user_id": "2025-01-XX"
    }
  }
}
```

## 🔄 Persistent Features

### Button Persistence
- **Restart Survival**: Registration buttons work after bot restarts
- **View Registration**: Automatic view re-registration on startup
- **State Management**: Maintains button state across sessions

### Data Persistence
- **Configuration**: All settings saved automatically
- **Registration History**: Complete registration tracking
- **Channel Links**: Maintains channel associations

## ⚠️ Important Notes

### Requirements
1. **Bot Permissions**: 
   - Manage Channels (create private channels)
   - Manage Roles (set channel permissions)
   - Send Messages (notifications)
   - Embed Links (rich embeds)

2. **Webhook Setup**: Required for notifications
3. **Administrator Permissions**: Required for setup and management

### Best Practices
1. **Test Webhook**: Always test webhook before going live
2. **Set Appropriate Cooldowns**: Prevent spam while allowing legitimate use
3. **Monitor Channels**: Regularly check project channels
4. **Backup Configuration**: Export settings regularly
5. **Clean Up Periodically**: Remove old/unused channels

### Limitations
- **Channel Limit**: Discord server channel limits apply
- **Permission Hierarchy**: Bot role must be higher than user roles
- **Rate Limits**: Discord API rate limits may apply
- **Storage**: Configuration stored locally in JSON files

## 🆘 Troubleshooting

### Common Issues

**Registration button not working:**
- Check bot permissions
- Verify webhook configuration
- Restart bot to re-register views

**Channels not creating:**
- Verify "Manage Channels" permission
- Check channel limit not exceeded
- Ensure bot role hierarchy

**Webhook not sending:**
- Test webhook URL validity
- Check webhook permissions
- Verify network connectivity

**Cooldown not working:**
- Check configuration file permissions
- Verify cooldown settings
- Clear data if corrupted

### Error Messages
- **"Setup Required"**: Run `!register setup` first
- **"Access Denied"**: Need administrator permissions
- **"Webhook Error"**: Invalid or inaccessible webhook URL
- **"Registration Failed"**: Check bot permissions and configuration

## 📞 Support

For support and bug reports:
- Visit: [zygnalbot.com/support](https://zygnalbot.com/support)
- Discord: [discord.gg/zygnalbot](https://discord.gg/zygnalbot)
- Documentation: [docs.zygnalbot.com](https://docs.zygnalbot.com)

## 🔄 Version History

- **v2.0.0**: Complete rewrite with private channels
- **v1.x.x**: Basic registration system
- **Current**: Enhanced features and stability

---

**Version**: 2.0.0 | **Author**: TheHolyOneZ | **Made for**: ZygnalBot

*This extension is part of the ZygnalBot ecosystem - Advanced Discord bot management made simple.*
