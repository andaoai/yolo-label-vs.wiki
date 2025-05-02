# YOLO Label VS - Plugin Wiki

## Introduction

YOLO Label VS is an extension designed for Visual Studio Code that enables quick browsing and editing of YOLO dataset annotations. Through YAML configuration files, it allows you to efficiently view and modify YOLO-formatted labels directly within VS Code, simplifying the management of computer vision datasets.

![YOLO Label VS Demo](https://github.com/andaoai/yolo-label-vs/blob/main/docs/images/demo.gif)

## Key Features

### Dataset Browsing
- **Quick View**: Instantly load and display YOLO-annotated images through YAML configuration files
- **Smooth Navigation**: Quickly move forward or backward through image collections using shortcuts (A/D)
- **Image Search**: Rapidly locate specific images within your dataset

### Annotation Management
- **Real-time Editing**: Modify existing annotations directly in VS Code
- **Visual Preview**: Intuitively display bounding boxes, segmentation areas, and label information
- **Multi-mode Support**: Support for both Box and Segmentation annotation modes

### User Interface
- **Interactive Controls**: Various function buttons including navigation, mode selector, label display controls, etc.
- **Zoom and Pan**: Support for image zooming and panning for detailed inspection
- **Label List**: Display all label information for the current image

## Technical Features

- **Lightweight Design**: Fast response, optimized for handling large datasets
- **YAML Integration**: Direct support for YAML configuration files
- **React Technology Stack**: Modern user interface built with React
- **Native VS Code Integration**: Seamlessly integrates into the VS Code development environment

## System Requirements

- Visual Studio Code 1.85.0 or higher
- Image files in your workspace
- YAML configuration files for YOLO format annotations

## Installation

1. Open VS Code
2. Press `Ctrl+P` to open the Quick Open dialog
3. Type `ext install andaoai.yolo-labeling-vs`
4. Press Enter to install

Alternatively, install directly from the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=andaoai.yolo-labeling-vs).

## Usage Guide

### Basic Operations

1. Open a folder containing YAML configuration files and corresponding images
2. Right-click on a YAML file in the explorer
3. Select "Open YOLO Labeling Panel"
4. Use the panel toolbar or shortcuts to browse and edit annotations

### Keyboard Shortcuts

#### Global Shortcuts
- `Ctrl+Y`: Open YOLO Labeling Panel

#### In Labeling Panel
- `D`: Next image
- `A`: Previous image
- `Ctrl+S`: Save labels
- `Ctrl+Wheel`: Zoom in/out centered on mouse position
- `Alt+Drag`: Pan the image when zoomed in
- `Wheel`: Scroll vertically when zoomed in
- `Shift+Wheel`: Scroll horizontally when zoomed in
- `Right-click`: Cancel polygon drawing (in segmentation mode)

#### Search Functionality
- `Down Arrow`: Move down through search results
- `Up Arrow`: Move up through search results
- `Enter`: Select the highlighted search result
- `Escape`: Close search results panel

### Annotation Modes

#### Box Mode
- Suitable for object detection tasks
- Support for adding, editing, and deleting rectangular bounding boxes

#### Segmentation Mode
- Suitable for instance segmentation tasks
- Support for adding, editing, and deleting polygon areas

## Version History

### 0.0.4 (2024-05-10)
- Simplified keyboard shortcuts for better usability
- Changed main shortcut from `Ctrl+Shift+Y` to `Ctrl+Y` for easier access
- Removed `Ctrl+Right` and `Ctrl+Left` shortcuts
- Improved UI by hiding scrollbar in label list
- Reduced extension package size

### 0.0.3 (2024-05-01)
- Added demo GIF showing extension functionality
- Added Chinese documentation
- Provided detailed packaging and publishing guides in both English and Chinese
- Improved documentation organization

### 0.0.1 (2024-04-30)
- Initial release
- Basic image labeling functionality
- YOLO format support
- Keyboard shortcuts support
- Configuration file support

## Frequently Asked Questions

### Q: What types of YOLO annotation formats does this plugin support?
A: The plugin supports standard YOLO format annotations, including both bounding box (bbox) and segmentation annotations.

### Q: Can I process multiple datasets in the same workspace?
A: Yes, you can process different datasets by opening different YAML configuration files.

### Q: How do I report issues or request new features?
A: Please submit issues or feature requests on our [GitHub repository](https://github.com/andaoai/yolo-label-vs/issues).

## Contribution and Support

We welcome community contributions! If you're interested in improving YOLO Label VS, please feel free to submit a Pull Request.

If you encounter any problems or have any suggestions, please visit our [GitHub repository](https://github.com/andaoai/yolo-label-vs) to submit an issue.

## License

This project is licensed under the MIT License - see the [LICENSE](./LICENSE) file for details. 