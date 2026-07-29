# ChessQt

A desktop chessboard application built with C++ and Qt.

![ChessQt demo](https://github.com/user-attachments/assets/a4ae1e3a-d32f-4304-8989-9048c8f88231)

## Features

- Standard chessboard setup
- Legal move highlighting
- Check and checkmate detection
- Practice mode
- Several test positions

## Current limitations

ChessQt is still under development. Castling, en passant, pawn promotion, stalemate, and draw rules are not yet implemented.

## Requirements

- Qt 5 or Qt 6 with Widgets and SVG support
- CMake 3.16 or newer
- A C++17-compatible compiler

### macOS with Homebrew

```bash
brew install cmake qt
```

## Build and run

```bash
cmake --preset debug
cmake --build --preset debug
```

On Linux:

```bash
./build/debug/ChessQt
```

On macOS:

```bash
open build/debug/ChessQt.app
```

After the initial configuration, you usually only need to rebuild:

```bash
cmake --build --preset debug
```

## License

Licensed under the MIT License. See [LICENSE](LICENSE).
