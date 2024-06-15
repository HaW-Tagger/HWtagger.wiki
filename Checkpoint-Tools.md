# Documentation Template for Hecate Tagger

## Table of Contents
1. [Overview](#overview)
2. [Main Tabs](#main-tabs)
   - [Database Tools](#database-tools)
   - [View Databases](#view-databases)
   - [Dataset Cleaning](#dataset-cleaning)
   - [Global Database](#global-database)
   - [Image Tools](#image-tools)
   - [Statistics](#statistics)
   - [Settings](#settings)
3. [Sub Tabs](#sub-tabs)
   - [Database Creation Tool](#database-creation-tool)
   - [Database Edit Tools](#database-edit-tools)
   - [Checkpoint Tools](#checkpoint-tools)
4. [Page Descriptions](#page-descriptions)
   - [Database Tools](#database-tools-page)
   - [Database Creation Tool](#database-creation-tool-page)
   - [Database Edit Tools](#database-edit-tools-page)
   - [Checkpoint Tools](#checkpoint-tools-page)
5. [How to Use](#how-to-use)

## Overview
Hecate Tagger is an application designed to simplify the creation of image-tag datasets, primarily for use with Stable Diffusion. It includes several integrated autotaggers, tag retrieval via API, fast image loading, a responsive tag management UI, color-coded tags, tag filtering, simple statistics, and many other features to assist users in creating, managing, and exporting tags and captions.

## Main Tabs

### Database Tools
This tab allows users to interact with databases. It includes functionalities for loading databases, adding new images, creating new databases, and saving databases.

### View Databases
This tab provides options to view and explore existing databases.

### Dataset Cleaning
This tab offers tools to clean and organize datasets by removing duplicates and unwanted data.

### Global Database
This tab is used for managing the global database settings and configurations.

### Image Tools
This tab includes various tools for image manipulation and management.

### Statistics
This tab displays statistical information about the datasets, including tag usage and image counts.

### Settings
This tab allows users to configure the application settings according to their preferences.

## Sub Tabs

### Database Creation Tool
This sub-tab under Database Tools is used for creating new databases. Users can input the database path, apply settings, and configure external tag sources, automatic tagging tools, and pre/post tagging options.

### Database Edit Tools
This sub-tab under Database Tools is used for editing existing databases. Users can modify tags, update images, and apply various editing tools.

### Checkpoint Tools
This sub-tab under Database Tools provides functionalities for managing and using checkpoints.

## Page Descriptions

### Database Tools Page
![Database Tools Page](file-EVpbQdnAjbpPOoVQrQmZwIF7)

#### Database Tools
- **Load Database**: Load an existing database from a specified path.
- **Add New Images**: Add new images to the currently loaded database.
- **Create Database**: Create a new database with the specified configurations.
- **Save Database**: Save the current state of the database.

#### External Tag Sources
- **Check danbooru**: Retrieve tags from the danbooru API.
- **Check gelbooru**: Retrieve tags from the gelbooru API.
- **Check rule34.xxx**: Retrieve tags from the rule34.xxx API.
- **Filter gelbooru tags**: Apply filters to gelbooru tags.
- **Filter rule34.xxx tags**: Apply filters to rule34.xxx tags.

#### Tags from Files
- **Enable**: Enable tag extraction from files.
- **Search for files with both the image extension and without**: Search for files with specified extensions for tags.

#### Captions from Files
- **Enable**: Enable caption extraction from files.
- **Search for files with both the image extension and without**: Search for files with specified extensions for captions.

### Database Creation Tool Page
![Database Creation Tool Page](file-Hqh2dAJXyT6enArHj1y1OVQ1)

#### Pre Process Tools
- **Convert images to PNG (destructive)**: Convert all images in the database to PNG format.
- **Rename images to MD5 (destructive)**: Rename all images in the database to their MD5 hash values.

#### Correct Database
- **Re-AutoTag images**: Re-run the autotagging process on all images.
- **Re-evaluate Aesthetics**: Re-evaluate the aesthetic scores of the images.
- **Re-Classify images**: Re-run the classification process on all images.
- **Filter images**: Apply filters to include or exclude certain images.
- **Check existence of images**: Verify the presence of all images in the database.
- **Rehash images in database**: Update the hash values of the images in the database.

#### Group Management Tools
- **Move files according to groupings (move images)**: Organize images into groups by moving them into respective folders.
- **Rebuild groups (doesn't move images, remove actual groups)**: Reorganize groups without moving images.

#### Output Captions/Tags
- **Main Trigger Tag(s)**: Primary tags for triggering the image captioning.
- **Secondary Trigger Tag(s)**: Secondary tags for triggering the image captioning.
- **Trigger Tags**: Enable or disable trigger tags.
- **Token Separator**: Configure the token separator.
- **Aesthetic Score**: Include aesthetic scores in the output.
- **Sentence**: Output tags as a sentence.
- **Sentence in token separator**: Separate sentences with the token separator.
- **Remove tag if included in sentence**: Exclude tags that are part of the sentence.
- **Create .txt Files**: Generate text files with the captions and tags.
- **Create sample TOML**: Generate a sample TOML configuration file.
- **Print unknown tags**: Print tags that are not recognized by the system.

### Database Edit Tools Page
This page provides tools to edit existing databases. Users can re-tag images, re-evaluate aesthetics, classify images, filter images, and manage groupings.

### Checkpoint Tools Page
![Checkpoint Tools Page](file-kwl8VFyaSBIi3KCEjyCAZFe2)

#### Checkpoint Tools
- **Rename all img files in db (update lat and cap json), also npz + txt**: Rename all image files in the database and update the corresponding JSON files.
- **Move All .npz and update metadata json**: Move all .npz files and update the metadata JSON.
- **Merge meta_cap.json**: Merge meta_cap.json files.
- **Create meta_cap.json**: Create a new meta_cap.json file.

## How to Use

1. **Load an Existing Database**:
   - Navigate to the Database Tools tab.
   - Enter the database path in the provided field.
   - Click "Load Database".

2. **Add New Images**:
   - Click "Add New Images" and select the images to be added.
   - Configure any additional settings if needed.

3. **Create a New Database**:
   - Enter the desired database path.
   - Configure the settings in the External Tag Sources, Tags from Files, and Captions from Files sections.
   - Click "Create Database".

4. **Save the Database**:
   - After making changes or adding new images, click "Save Database" to save the current state.

5. **Retrieve Tags via API**:
   - Check the desired sources (e.g., danbooru, gelbooru, rule34.xxx).
   - Apply any filters as necessary.
   - Enable "Retrieve Tags Via API" to fetch tags automatically.

6. **Automatic Tagging Tools**:
   - Enable the desired tools such as taggers, aesthetic scorers, and classifiers.

7. **PrePost Tagging Options**:
   - Configure options to rename images, convert formats, move duplicates, and create groups based on folder structure.

8. **Correct Database**:
   - Use the tools to re-tag, re-evaluate, and re-classify images.
   - Filter images and check their existence in the database.
   - Rehash images to update their hash values.

9. **Group Management Tools**:
   - Move files according to groupings or rebuild groups without moving images.

10. **Output Captions/Tags**:
    - Configure main and secondary trigger tags.
    - Set options for trigger tags, token separators, aesthetic scores, and sentence formatting.
    - Generate text files or a sample TOML configuration file.
    - Print unknown tags if needed.

11. **Checkpoint Tools**:
    - Rename all image files in the database and update the JSON files.
    - Move all .npz files and update the metadata JSON.
    - Merge or create new meta_cap.json files.

This template provides a structured overview of the Hecate Tagger application, including its main features, functionalities, and usage instructions.