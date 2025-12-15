This page lists the different parameters, default values, and a short description. Some of the parameters are only valid in the wasabi_dev_branch, so check the config.ini and look at the corresponding parameter names.

I copy-pasted the config.ini contents and I added description that follows a # sign, if value ranges are in [] in the description. The default value are intended for casual users and some default values are intentionally set low to be lightweight and low memory usage, I will also put my config values in () for some of them.
This follows the parameter order in resources\parameters.py, the values are the default parameters

[General]
- similarity_threshold = 0.7 # [0~1], used in image view, image similarity above this value is considered similar images.
- external_image_editor_path = "" # [str], store a path to a image editing/viewing .exe file, ex "C:\Program Files\...\Photoshop.exe" 

[Interface]
- font_name = Segoe Ui # any font name supported by pyside6
- font_size = 12  # general font size for the UI
- view_page_count = 250 # int,(I use 500), this limits the number of images loaded on one page
- image_load_size = 128 # int, (I use 384) this is the max size of the thumbnail that's cached. The thumbnail can be scaled smaller in the UI, but the underlying cached image size is controlled by this
- database_view_tooltip = True # bool, this enables tooltips to show up in the image view
- double_click = True # bool, controls the number of clicks (single vs double) needed to edit/interact with the tags
- hide_sentence_in_view = True # bool, expands or hide a UI section for storing sentences
- default_path = "" # str, you can set a specific default path that is always in the directory input line for the database
- db_history_trigger_min_img_change_requirment = 20 # int, the number of images needed to be changed with multi-select for a temp history to be saved
- view_load_images = True # bool, this enables image thumbnail-ing, turn this off will use the default image as placeholder and lower memory usage
- view_placeholder_default_path = resources/images/default.png # str, path to a img file used as placeholder for the setting above
- doubling_image_thumbnail_max_size = False # bool, # this doubles the thumbnail size and move the image-size slider's position to be in the middle so you can upscale the thumbnail in the image view, it's better to directly modify the image_load_size.
- save_manual_names_to_favorites_file = False # bool, (I have it on, cause I need the manually added char names for myself) this adds manually added character names in the manual category (list in tag_categories.csv, categories are hardcoded inside tag_categories.py)
- tagview_diff_click_vs_enter_behavior = False # bool, (I use True), this changes the behavior when the user use arrow-key to select and enter or select via click when adding tags in the tag view. Pressing enter will add the selected tag(s) and clicking will add the tag to the lineedit, but not add the tag to the image, allowing the user to list out tags separated by commas
- sort_autocompletion_by_frequency = True # bool, checks the resources directory for a tag_frequency.txt (each line stores the tag_frequency of the database or some external site's frequency in the format int : tag) which will order the autocompleter by the frequency/usage rate
- max_stored_directories = 10 # int, the max number of recent directories stored
- import_special_categories_to_favorites = False # bool, # not used in tagger
- favorite_tag_tree_collapse_threshold = 8 # int, in the image_view, there's a favorites section and tags are organized under tag categories, categories with more than this number of elements are collapsed
- favorite_tag_tree_path = resources/favourites.txt # str, dir location to store/load the favorites tags



[Taggers] # tags below are parameters for the tagger models and I would keep most of the values as is, maybe edit the threshold if needed
- automatic_tagger = SWINV2V3,WDEVA02LARGEV3
- downsample_interpolation_method = bicubic
- swinv2_folder = models\SwinV2\
- swinv2v3_folder = models\SwinV2v3\
- swinv2_preference = v2v3
- swinv2_threshold = 0.55
- swinv2_enable_character = True
- swinv2_character_threshold = 0.5
- swinv2_character_count_threshold = 250
- caformer_folder = models\ML-danbooru-caformer
- caformer_threshold = 0.7
- max_batch_size = 8
- aesthetic_folder = models\anime_aest\
- classifier_folder = models\anime_classifier\
- person_detect_folder = models/person_detect/
- head_detect_folder = models/head_detect/
- hand_detect_folder = models/hand_detect/
- text_detect_folder = models/det/ch_PP-OCRv4_det
- completeness_folder = models/anime_completeness/
- detection_small_resolution = 512
- detection_text_resolution = 768
- eva02_large_v3_folder = models/wd-eva02-large-tagger-v3/
- wdeva02_large_threshold = 0.55



[Database] # below are misc parameters used in different section of the app
- main_database_folder = database\
- keep_token_tags_separator = |||    # str, string used as token separator when outputing tags as txt or json
- remove_transparency_from_images = True # checkbox is linked, but value is not used
- save_similarity_group_file = True # save a similarity.json file in the database location when the user calculates similarity for caching
- similarity_file_name = similarity.json # filename for the setting above
- discard_folder_name_from_search = TO EDIT,to edit,DISCARDED,discarded,DUPLICATES,duplicates
- max_images_loader_thread = 24 # int, dataloader max size
- max_4k_pixel_save_multiplier = 10 
- max_databases_view_backup = 5
- frequency_rare_tag_threshold = 0.02
- merge_rectangle_overlap_threshold = 0.9
- text_rect_add_tag = False
- bucket_size = 1536
- bucket_steps = 64


[Filter] # setting for the default behavior for the filter system
- filter_remove_series = True
- filter_remove_metadata = False
- filter_remove_characters = False
- filter_multiple_gender_count = True
- highlight_missing_implied_tags = True



[Exporting] # extra options for exporting, there's other presets in the UI, so you can change the values tied to the custom preset and other values are useful for when you're exporting database for checkpoint training/finetuning, not really useful for lora creations. 
- custom_export_height = 1024
- custom_export_width = 1024
- custom_export_bucket_steps = 64
- toml_sample_max_count = 5
- export_negative_prompt_sd1.0 = worst quality, bad quality
- export_negative_prompt_sd1.5 = worst quality, bad quality
- export_negative_prompt_sdxl = monochrome, greyscale, furry, pony, blurry, simple background
- export_negative_prompt_sdxl_x1.5 = worst quality, comic, multiple views, bad quality, low quality, lowres, bad anatomy, bad hands, scan artifacts, signature, jpeg artifacts, extra digits, fewer digits
- export_negative_prompt_custom = worst quality, bad quality
- export_prepend_positive_prompt_sd1.0 = masterpiece, best quality
- export_prepend_positive_prompt_sd1.5 = masterpiece, best quality
- export_prepend_positive_prompt_sdxl = score_7_up, source_anime
- export_prepend_positive_prompt_sdxl_x1.5 = masterpiece, best quality
- export_prepend_positive_prompt_custom = score_7_up, source_anime
- export_sample_steps = 24
- export_cfg_scale = 7
- custom_scores_6 = masterpiece
- custom_scores_5 = best
- custom_scores_4 = great
- custom_scores_3 = good
- custom_scores_2 = average
- custom_scores_1 = worse
- custom_scores_0 = worst