# The Complete Beginner's Guide to Building a Desktop Bar with Quickshell

Here's a proper table of contents for your guide:

# Table of Contents

1. [Introduction: What You're About to Create](#introduction-what-youre-about-to-create)
   1.1 [What is Quickshell?](#what-is-quickshell)
   1.2 [What We're Building](#what-were-building)

2. [Part 1: Getting Started - Installation](#part-1-getting-started---installation)
   2.1 [What You Need First](#what-you-need-first)
   2.2 [Installation Instructions](#installation-instructions)
      - 2.2.1 [For NixOS Users](#for-nixos-users)
      - 2.2.2 [For Arch Linux Users](#for-arch-linux-users)
      - 2.2.3 [For Gentoo Users](#for-gentoo-users)
      - 2.2.4 [For Other Linux Distributions](#for-other-linux-distributions)

3. [Part 2: Your First Program - "Hello World"](#part-2-your-first-program---hello-world)
   3.1 [What is a QML File?](#what-is-a-qml-file)
   3.2 [Step 1: The Basic Structure](#step-1-the-basic-structure)
   3.3 [Breaking It Down (Like a Cooking Show)](#breaking-it-down-like-a-cooking-show)
   3.4 [Running Your First Program](#running-your-first-program)

4. [Part 3: Creating an Actual Bar (Not Just a Floating Window)](#part-3-creating-an-actual-bar-not-just-a-floating-window)
   4.1 [What's the Difference?](#whats-the-difference)
   4.2 [New Concepts Explained](#new-concepts-explained)

5. [Part 4: Adding Workspaces (Your Virtual Desktops)](#part-4-adding-workspaces-your-virtual-desktops)
   5.1 [What Are Workspaces?](#what-are-workspaces)
   5.2 [Breaking Down the New Parts](#breaking-down-the-new-parts)

6. [Part 5: Adding System Statistics (CPU & Memory)](#part-5-adding-system-statistics-cpu--memory)
   6.1 [How We Get System Info](#how-we-get-system-info)
   6.2 [Adding CPU Monitoring](#adding-cpu-monitoring)
   6.3 [Making It Update Automatically](#making-it-update-automatically)

7. [Part 6: Adding Memory Monitoring and a Clock](#part-6-adding-memory-monitoring-and-a-clock)
   7.1 [Memory Usage Widget](#memory-usage-widget)
   7.2 [Adding a Live Clock](#adding-a-live-clock)
   7.3 [Adding Visual Separators](#adding-visual-separators)

8. [Part 7: The Complete Bar - Putting It All Together](#part-7-the-complete-bar---putting-it-all-together)
   8.1 [Complete final-bar.qml Code](#complete-final-barqml-code)

9. [Part 8: Key Concepts Cheat Sheet](#part-8-key-concepts-cheat-sheet)
   9.1 [QML Concepts and Real-World Analogies](#qml-concepts-and-real-world-analogies)

10. [Part 9: Where to Go From Here](#part-9-where-to-go-from-here)
    10.1 [Easy Modifications to Try](#easy-modifications-to-try)
    10.2 [Next Tutorial Projects](#next-tutorial-projects)
    10.3 [Resources](#resources)

11. [Final Thoughts](#final-thoughts)

## 📚 **Introduction: What You're About to Create**

Hey there! I'm Tony, and I'm going to walk you through creating your own custom desktop status bar from absolute scratch. If you've never coded before, or if terms like "QML" or "shell commands" sound intimidating, don't worry - I'll explain everything step by step.

### What is Quickshell?
Think of Quickshell as **digital LEGO blocks** for your computer screen. Just like you can snap LEGO pieces together to build anything, Quickshell lets you snap together code "blocks" to create custom widgets for your desktop. You can build:
- **Status bars** (what we're making today!)
- **Wallpaper managers** with cool effects
- **Dashboard overlays** with system information
- **Screen lock widgets**
- And much more!

### What We're Building
By the end of this guide, you'll have a professional-looking bar that shows:
- Which workspace you're currently using
- Your computer's CPU usage
- Your memory (RAM) usage
- A live updating clock
- All with nice colors and clickable elements!

---

## 🚀 **Part 1: Getting Started - Installation**

### What You Need First
Before we start coding, we need to install Quickshell. The installation is different depending on what operating system you're using.

**Important:** Quickshell works best on Linux systems with Wayland (a newer display system for Linux). We're specifically using **Hyprland** as our window manager today.

### Installation Instructions

#### For NixOS Users
If you're using NixOS, add this to your configuration:
```nix
{
  environment.systemPackages = with pkgs; [
    quickshell
  ];
}
```
**Translation:** This tells your system "please include the Quickshell program when you're installing everything."

#### For Arch Linux Users
Open your terminal and type:
```bash
yay -S quickshell-git
```
**What this does:** This downloads and installs Quickshell from a repository (like an app store for programmers).

#### For Gentoo Users
You'll need to build it from source (like baking a cake from scratch instead of buying it pre-made):
```bash
git clone https://github.com/outfoxxed/quickshell
cd quickshell
# Follow the build instructions in their README
```

#### For Other Linux Distributions
Check the [Quickshell Documentation](https://github.com/outfoxxed/quickshell) for instructions specific to your system.

---

## 💻 **Part 2: Your First Program - "Hello World"**

### What is a QML File?
Think of a QML file as a **recipe card** for your widget. It lists all the ingredients (elements) and instructions (properties) needed to create what you see on screen.

Let's create our first recipe! Create a file called `01-hello.qml` in `~/.config/testshell/`

### Step 1: The Basic Structure
```qml
import Quickshell
import QtQuick

FloatingWindow {
    visible: true
    width: 200
    height: 100

    Text {
        anchors.centerIn: parent
        text: "Hello, Quickshell!"
        color: "#0db9d7"
        font.pixelSize: 18
    }
}
```

### Breaking It Down (Like a Cooking Show)
1. **`import Quickshell`** and **`import QtQuick`**
   - Think of these as opening your toolbox. You're saying "I need my Quickshell tools and my basic UI tools."

2. **`FloatingWindow { ... }`**
   - This creates a window that floats on your screen (like a sticky note).
   - `visible: true` means "show this window"
   - `width: 200` and `height: 100` set the size (200 pixels wide, 100 pixels tall)

3. **`Text { ... }`**
   - This creates text inside the window.
   - `anchors.centerIn: parent` means "center this text inside its container"
   - `text: "Hello, Quickshell!"` is what actually gets displayed
   - `color: "#0db9d7"` sets the color (this is a cyan/blue color)
   - `font.pixelSize: 18` makes the text 18 pixels tall

### Running Your First Program
Open your terminal and type:
```bash
qs -p ~/.config/testshell/01-hello.qml
```
You should see a small blue window with "Hello, Quickshell!" appear on your screen!

**Congratulations!** 🎉 You just ran your first Quickshell program.

---

## 🎨 **Part 3: Creating an Actual Bar (Not Just a Floating Window)**

### What's the Difference?
- **FloatingWindow**: Like a sticky note - floats above everything
- **PanelWindow**: Like a shelf - docks to an edge and other windows won't cover it

Let's upgrade to a proper bar. Create `02-bar.qml`:

```qml
import Quickshell
import Quickshell.Wayland
import QtQuick

PanelWindow {
    anchors.top: true
    anchors.left: true
    anchors.right: true
    implicitHeight: 30
    color: "#1a1b26"

    Text {
        anchors.centerIn: parent
        text: "My First Bar"
        color: "#a9b1d6"
        font.pixelSize: 14
    }
}
```

### New Concepts Explained:
1. **`import Quickshell.Wayland`**
   - Adds special tools for working with Wayland (the display system)

2. **`PanelWindow`**
   - This is our "shelf" that docks to the screen edge

3. **`anchors.top: true`**
   - "Stick to the top of the screen"
   - `anchors.left: true` and `anchors.right: true` mean "stretch from left edge to right edge"

4. **`implicitHeight: 30`**
   - Makes the bar 30 pixels tall

5. **`color: "#1a1b26"`**
   - Sets a dark blue/black background color

Run it with:
```bash
qs -p ~/.config/testshell/02-bar.qml
```

You should now see a dark bar across the top of your screen with "My First Bar" in the center!

---

## 🔧 **Part 4: Adding Workspaces (Your Virtual Desktops)**

### What Are Workspaces?
Think of workspaces as **different rooms** in your computer house. You might have:
- Room 1: Web browser
- Room 2: Code editor  
- Room 3: Music player
- Etc.

Let's add indicators for these rooms. Create `03-workspaces.qml`:

```qml
import Quickshell
import Quickshell.Wayland
import Quickshell.Hyprland
import QtQuick
import QtQuick.Layouts

PanelWindow {
    anchors.top: true
    anchors.left: true
    anchors.right: true
    implicitHeight: 30
    color: "#1a1b26"

    RowLayout {
        anchors.fill: parent
        anchors.margins: 8

        Repeater {
            model: 9

            Text {
                property var ws: Hyprland.workspaces.values.find(w => w.id === index + 1)
                property bool isActive: Hyprland.focusedWorkspace?.id === (index + 1)
                text: index + 1
                color: isActive ? "#0db9d7" : (ws ? "#7aa2f7" : "#444b6a")
                font { pixelSize: 14; bold: true }

                MouseArea {
                    anchors.fill: parent
                    onClicked: Hyprland.dispatch("workspace " + (index + 1))
                }
            }
        }

        Item { Layout.fillWidth: true }
    }
}
```

### Breaking Down the New Parts:

1. **`import Quickshell.Hyprland`**
   - Adds tools to talk to Hyprland (your window manager)

2. **`import QtQuick.Layouts`**
   - Adds tools for arranging things in rows and columns

3. **`RowLayout`**
   - "Arrange my children in a horizontal row"

4. **`anchors.fill: parent`**
   - "Fill the entire space of your parent container"
   - `anchors.margins: 8` adds 8 pixels of space around the edges

5. **`Repeater`**
   - This is like a **copy machine**! It takes `model: 9` (make 9 copies) and creates 9 number boxes

6. **Inside each Text element:**
   - `property var ws`: Checks if workspace exists
   - `property bool isActive`: Checks if this is the current workspace
   - Color logic: Cyan if active, blue if exists, gray if empty
   - `MouseArea`: Makes it clickable
   - `onClicked`: When clicked, switch to that workspace

7. **`Item { Layout.fillWidth: true }`**
   - A "spacer" that pushes everything to the left

---

## 📊 **Part 5: Adding System Statistics (CPU & Memory)**

### How We Get System Info
We use **shell commands** (like typing in terminal) and capture their output. It's like asking your computer "Hey, how busy are you right now?" and it answers with numbers.

First, let's organize our colors better by creating **theme properties**:

```qml
PanelWindow {
    id: root
    property color colBg: "#1a1b26"
    property color colFg: "#a9b1d6"
    property color colMuted: "#444b6a"
    property color colCyan: "#0db9d7"
    property color colBlue: "#7aa2f7"
    property color colYellow: "#e0af68"
    property string fontFamily: "JetBrainsMono Nerd Font"
    property int fontSize: 14
    
    // ... rest of your code ...
}
```

**What this does:** Creates a color palette we can reuse everywhere. Think of it like choosing paint colors before painting a room.

### Adding CPU Monitoring
```qml
import Quickshell.Io  // Add this import at the top

// Inside your PanelWindow, add these properties:
property int cpuUsage: 0
property var lastCpuIdle: 0
property var lastCpuTotal: 0

// And this Process block:
Process {
    id: cpuProc
    command: ["sh", "-c", "head -1 /proc/stat"]
    stdout: SplitParser {
        onRead: data => {
            if (!data) return
            var p = data.trim().split(/\s+/)
            var idle = parseInt(p[4]) + parseInt(p[5])
            var total = p.slice(1, 8).reduce((a, b) => a + parseInt(b), 0)
            if (lastCpuTotal > 0) {
                cpuUsage = Math.round(100 * (1 - (idle - lastCpuIdle) / (total - lastCpuTotal)))
            }
            lastCpuTotal = total
            lastCpuIdle = idle
        }
    }
    Component.onCompleted: running = true
}
```

**Translation:** Every time we run this command, it reads CPU statistics, does some math, and calculates what percentage of your CPU is being used.

### Making It Update Automatically
We need a timer to check CPU usage regularly:

```qml
Timer {
    interval: 2000        // Check every 2 seconds
    running: true         // Start immediately
    repeat: true          // Keep repeating forever
    onTriggered: cpuProc.running = true  // Run the CPU check
}
```

---

## ⏰ **Part 6: Adding Memory Monitoring and a Clock**

### Memory Usage Widget
```qml
// Add to your properties:
property int memUsage: 0

// Add this Process block:
Process {
    id: memProc
    command: ["sh", "-c", "free | grep Mem"]
    stdout: SplitParser {
        onRead: data => {
            if (!data) return
            var parts = data.trim().split(/\s+/)
            var total = parseInt(parts[1]) || 1
            var used = parseInt(parts[2]) || 0
            memUsage = Math.round(100 * used / total)
        }
    }
    Component.onCompleted: running = true
}

// Update your timer to check both:
Timer {
    interval: 2000
    running: true
    repeat: true
    onTriggered: {
        cpuProc.running = true
        memProc.running = true
    }
}
```

### Adding a Live Clock
```qml
Text {
    id: clock
    text: Qt.formatDateTime(new Date(), "ddd, MMM dd - HH:mm")

    Timer {
        interval: 1000  // Update every second
        running: true
        repeat: true
        onTriggered: clock.text = Qt.formatDateTime(new Date(), "ddd, MMM dd - HH:mm")
    }
}
```

**What this does:** Creates a text element that shows the date and time, and updates itself every second.

### Adding Visual Separators
Between widgets, add:
```qml
Rectangle { 
    width: 1; 
    height: 16; 
    color: root.colMuted 
}
```
This creates a thin vertical line to separate different sections of your bar.

---

## 🏆 **Part 7: The Complete Bar - Putting It All Together**

Here's your complete `final-bar.qml`:

```qml
import Quickshell
import Quickshell.Wayland
import Quickshell.Io
import Quickshell.Hyprland
import QtQuick
import QtQuick.Layouts

PanelWindow {
    id: root

    // ===== THEME COLORS =====
    property color colBg: "#1a1b26"      // Background
    property color colFg: "#a9b1d6"      // Text
    property color colMuted: "#444b6a"   // Inactive elements
    property color colCyan: "#0db9d7"    // Active workspace
    property color colBlue: "#7aa2f7"    // Existing workspaces
    property color colYellow: "#e0af68"  // CPU
    property string fontFamily: "JetBrainsMono Nerd Font"
    property int fontSize: 14

    // ===== SYSTEM DATA =====
    property int cpuUsage: 0
    property int memUsage: 0
    property var lastCpuIdle: 0
    property var lastCpuTotal: 0

    // ===== CPU MONITOR =====
    Process {
        id: cpuProc
        command: ["sh", "-c", "head -1 /proc/stat"]
        stdout: SplitParser {
            onRead: data => {
                if (!data) return
                var p = data.trim().split(/\s+/)
                var idle = parseInt(p[4]) + parseInt(p[5])
                var total = p.slice(1, 8).reduce((a, b) => a + parseInt(b), 0)
                if (lastCpuTotal > 0) {
                    cpuUsage = Math.round(100 * (1 - (idle - lastCpuIdle) / (total - lastCpuTotal)))
                }
                lastCpuTotal = total
                lastCpuIdle = idle
            }
        }
        Component.onCompleted: running = true
    }

    // ===== MEMORY MONITOR =====
    Process {
        id: memProc
        command: ["sh", "-c", "free | grep Mem"]
        stdout: SplitParser {
            onRead: data => {
                if (!data) return
                var parts = data.trim().split(/\s+/)
                var total = parseInt(parts[1]) || 1
                var used = parseInt(parts[2]) || 0
                memUsage = Math.round(100 * used / total)
            }
        }
        Component.onCompleted: running = true
    }

    // ===== UPDATE TIMER =====
    Timer {
        interval: 2000
        running: true
        repeat: true
        onTriggered: {
            cpuProc.running = true
            memProc.running = true
        }
    }

    // ===== BAR WINDOW SETTINGS =====
    anchors.top: true
    anchors.left: true
    anchors.right: true
    implicitHeight: 30
    color: root.colBg

    // ===== MAIN LAYOUT =====
    RowLayout {
        anchors.fill: parent
        anchors.margins: 8
        spacing: 8

        // ----- WORKSPACES (Left side) -----
        Repeater {
            model: 9
            Text {
                property var ws: Hyprland.workspaces.values.find(w => w.id === index + 1)
                property bool isActive: Hyprland.focusedWorkspace?.id === (index + 1)
                text: index + 1
                color: isActive ? root.colCyan : (ws ? root.colBlue : root.colMuted)
                font { 
                    family: root.fontFamily; 
                    pixelSize: root.fontSize; 
                    bold: true 
                }
                MouseArea {
                    anchors.fill: parent
                    onClicked: Hyprland.dispatch("workspace " + (index + 1))
                }
            }
        }

        // ----- SPACER (Pushes everything right) -----
        Item { Layout.fillWidth: true }

        // ----- CPU WIDGET -----
        Text {
            text: "CPU: " + cpuUsage + "%"
            color: root.colYellow
            font { 
                family: root.fontFamily; 
                pixelSize: root.fontSize; 
                bold: true 
            }
        }

        // ----- DIVIDER -----
        Rectangle { 
            width: 1; 
            height: 16; 
            color: root.colMuted 
        }

        // ----- MEMORY WIDGET -----
        Text {
            text: "Mem: " + memUsage + "%"
            color: root.colCyan
            font { 
                family: root.fontFamily; 
                pixelSize: root.fontSize; 
                bold: true 
            }
        }

        // ----- DIVIDER -----
        Rectangle { 
            width: 1; 
            height: 16; 
            color: root.colMuted 
        }

        // ----- CLOCK WIDGET -----
        Text {
            id: clock
            color: root.colBlue
            font { 
                family: root.fontFamily; 
                pixelSize: root.fontSize; 
                bold: true 
            }
            text: Qt.formatDateTime(new Date(), "ddd, MMM dd - HH:mm")
            Timer {
                interval: 1000
                running: true
                repeat: true
                onTriggered: clock.text = Qt.formatDateTime(new Date(), "ddd, MMM dd - HH:mm")
            }
        }
    }
}
```

Run your masterpiece:
```bash
qs -p ~/.config/testshell/final-bar.qml
```

---

## 📚 **Part 8: Key Concepts Cheat Sheet**

| Concept | What It Is | Real-World Analogy |
|---------|------------|-------------------|
| **QML** | The language we write in | Recipe instructions |
| **Element** | A building block (Text, Rectangle, etc.) | LEGO brick |
| **Property** | A setting or value (color, size, etc.) | Knob on a stereo |
| **PanelWindow** | A docked window | Shelf on a wall |
| **RowLayout** | Horizontal arrangement | Books on a shelf |
| **Repeater** | Makes multiple copies | Copy machine |
| **Process** | Runs shell commands | Asking a question |
| **Timer** | Triggers actions at intervals | Kitchen timer |
| **MouseArea** | Makes things clickable | Button on a remote |
| **anchors** | Positioning system | Magnets that snap things together |

---

## 🚀 **Part 9: Where to Go From Here**

You've just built a fully functional desktop bar! Here are some ideas for your next projects:

### Easy Modifications to Try:
1. **Change the colors** - Edit the `colBg`, `colCyan`, etc. properties
2. **Add more workspaces** - Change `model: 9` to `model: 12`
3. **Add battery percentage** (for laptops)
4. **Add network status** (Wi-Fi strength)
5. **Add volume control**

### Next Tutorial Projects:
- **Wallpaper manager** with smooth transitions
- **Dashboard overlay** with system stats
- **Screen lock widget** with password entry
- **Notification center** that collects all your alerts

### Resources:
- **[Official Quickshell Documentation](https://github.com/outfoxxed/quickshell)** - Your complete reference
- **[My YouTube Channel](https://youtube.com/@tonybtw)** - More video tutorials
- **[My Website](https://tonybtw.com)** - Written guides and examples
- **[Support My Work](https://ko-fi.com/tonybtw)** - If you found this helpful!

---

## 💭 **Final Thoughts**

Remember: **Everyone starts as a beginner**. The code we wrote today might seem complex now, but each part does one simple thing. Like learning any language (Spanish, French, or QML), it takes practice.

**The most important thing:** Don't be afraid to experiment! Try changing numbers, colors, and text. The worst that can happen is you need to restart Quickshell.

You now have the foundation to build almost any desktop widget you can imagine. What will you create next?

Happy coding! 🚀

– Tony, btw