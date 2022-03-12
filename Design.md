# App

- Main entry of the application
- Controls the layout
- Handle unsaved warning
- Handle parameters from URL
- Detect which version of VideoLoader should be used

## Screenshot

![app](https://raw.githubusercontent.com/anucvml/vidat/main/doc/img/app.png)

## Components

- **Drawer** contains left side panel
- **VideoLoader** global video loader, cache video frames

# Annotation

- Annotation page container

## Screenshot

![Annotation](https://raw.githubusercontent.com/anucvml/vidat/main/doc/img/annotation.png)

## Components

![Sections](https://raw.githubusercontent.com/anucvml/vidat/main/doc/img/annotation-sections.png)

- **AnnotationSkeleton** skeleton page for no video state
- **KeyframePanel** controls keyframes
    - **KeyframeTable** edit keyframes
- **ControlPanel** copy, mode and options
- **CanvasPanel** main annotation panel
    - **filmStrip** decoration
    - **ObjectTable** table for object annotation
    - **RegionTable** table for region annotation
    - **SkeletonTable** table for skeleton annotation
- **ActionTable** table for action annotation

# Configuration

- configuration page container

## Screenshot

![configuration](https://raw.githubusercontent.com/anucvml/vidat/main/doc/img/configuration.png)

## Components

- **ObjectLabelTable** table for object label
  ![ObjectLabelTable](https://raw.githubusercontent.com/anucvml/vidat/main/doc/img/ObjectLabelTable.png)
- **ActionLabelTable** table for object label
  ![ActionLabelTable](https://raw.githubusercontent.com/anucvml/vidat/main/doc/img/ActionLabelTable.png)
- **SkeletonTypeTable** table for skeleton type
  ![SkeletonTypeTable](https://raw.githubusercontent.com/anucvml/vidat/main/doc/img/SkeletonTypeTable.png)
    - **SkeletonTypePreview** preview for skeleton type
      ![SkeletonTypePreview](https://raw.githubusercontent.com/anucvml/vidat/main/doc/img/SkeletonTypePreview.png)

# Preference

- **Default FPS** the default fps for video
- **Objects** show objects mode or not
- **Regions** show regions mode or not
- **Skeletons** show skeletons mode or not
- **Actions / Video segments** show actions panel or not

## Screenshot

![preference](https://raw.githubusercontent.com/anucvml/vidat/main/doc/img/preference.png)

# Help

- Help section
- Keyboard shortcut section
- Tutorial videos section

## Screenshot

![help](https://raw.githubusercontent.com/anucvml/vidat/main/doc/img/help.png)

# About

- About page container

## Screenshot

![about](https://raw.githubusercontent.com/anucvml/vidat/main/doc/img/about.png)

## Components

- **ContributorCard** card for each contributor's information

# NotFound

- Fallback page

## Screenshot

![notfound](https://raw.githubusercontent.com/anucvml/vidat/main/doc/img/notfound.png)
