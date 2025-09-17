# IPTV Android Application

A modern Android application for streaming IPTV channels with support for M3U playlists.

## Features

- **Channel List**: Browse and search through IPTV channels
- **Video Streaming**: High-quality video playback using ExoPlayer
- **M3U Playlist Support**: Load channels from M3U playlist URLs
- **Search Functionality**: Find channels by name or group
- **Modern UI**: Clean and intuitive user interface
- **Landscape Mode**: Optimized for TV viewing experience
- **Custom Player Controls**: Full-featured video player with custom controls

## Screenshots

The app features a split-screen layout with:
- Left panel: Channel list with search functionality
- Right panel: Video player with custom controls

## Installation

### Prerequisites

- Android Studio Arctic Fox or later
- Android SDK 21 (Android 5.0) or higher
- Internet connection for streaming

### Build Instructions

1. Clone or download this project
2. Open the project in Android Studio
3. Sync the project with Gradle files
4. Build and run the application

### Dependencies

The app uses the following main dependencies:
- **ExoPlayer**: For video streaming and playback
- **Glide**: For image loading (channel logos)
- **Retrofit**: For network requests
- **Kotlin Coroutines**: For asynchronous operations
- **Material Design**: For modern UI components

## Usage

### Adding Playlists

1. Tap the "Add Playlist" button
2. Enter the M3U playlist URL
3. The app will automatically parse and load all channels

### Playing Channels

1. Browse the channel list on the left
2. Tap any channel to start playback
3. Use the custom player controls for playback management

### Searching Channels

1. Use the search bar to filter channels
2. Search by channel name or group
3. Results update in real-time

## Supported Formats

- **Video**: HLS (m3u8), MP4, and other ExoPlayer supported formats
- **Playlists**: M3U and M3U8 formats
- **Channel Logos**: PNG, JPG, and other image formats

## Sample Channels

The app comes with sample channels for demonstration:
- CNN (News)
- BBC News (News)
- ESPN (Sports)
- Discovery Channel (Documentary)

## Technical Details

### Architecture

- **MVVM Pattern**: Clean separation of concerns
- **Kotlin**: Modern Android development language
- **View Binding**: Type-safe view references
- **Coroutines**: Asynchronous programming

### Key Components

- `MainActivity`: Main interface with channel list and player
- `PlayerActivity`: Full-screen video player
- `ChannelAdapter`: RecyclerView adapter for channel list
- `M3UParser`: Utility for parsing M3U playlists
- `IPTVChannel`: Data model for channel information

### Permissions

The app requires the following permissions:
- `INTERNET`: For streaming video content
- `ACCESS_NETWORK_STATE`: For network connectivity checks
- `WAKE_LOCK`: To keep screen on during playback

## Customization

### Adding New Features

1. **EPG Support**: Add electronic program guide functionality
2. **Favorites**: Implement channel favorites system
3. **Parental Controls**: Add content filtering
4. **Recording**: Implement DVR functionality
5. **Multi-language**: Add internationalization support

### UI Customization

- Modify colors in `colors.xml`
- Update themes in `themes.xml`
- Customize layouts in the `layout` folder
- Add new drawable resources as needed

## Troubleshooting

### Common Issues

1. **Channels not loading**: Check internet connection and playlist URL
2. **Video not playing**: Ensure the stream URL is accessible
3. **App crashes**: Check device compatibility (Android 5.0+)

### Debug Mode

Enable debug logging by setting the app to debug mode in Android Studio.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is open source and available under the MIT License.

## Disclaimer

This application is for educational and personal use only. Users are responsible for ensuring they have the right to access and stream the content they use with this application.

## Support

For issues and questions:
1. Check the troubleshooting section
2. Review the code documentation
3. Create an issue in the project repository

---

**Note**: This is a demonstration IPTV application. Make sure you have proper rights to stream any content you use with this application.
# IPTV-APP
