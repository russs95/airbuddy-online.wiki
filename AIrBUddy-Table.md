CREATE TABLE `communities_tb` (
  `community_id` int NOT NULL AUTO_INCREMENT,
  `com_name` varchar(255) COLLATE utf8mb4_unicode_ci NOT NULL,
  `com_country` varchar(100) COLLATE utf8mb4_unicode_ci NOT NULL,
  `com_type` varchar(100) COLLATE utf8mb4_unicode_ci NOT NULL,
  `com_location_full` text COLLATE utf8mb4_unicode_ci,
  `com_lang` varchar(50) COLLATE utf8mb4_unicode_ci NOT NULL,
  `com_status` varchar(50) COLLATE utf8mb4_unicode_ci DEFAULT 'active',
  `created_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `country_id` int DEFAULT NULL,
  PRIMARY KEY (`community_id`),
  KEY `idx_communities_country` (`country_id`),
  KEY `idx_communities_status` (`com_status`),
  CONSTRAINT `fk_communities_country` FOREIGN KEY (`country_id`) REFERENCES `countries_tb` (`country_id`) ON DELETE SET NULL ON UPDATE CASCADE
) ENGINE = InnoDB AUTO_INCREMENT = 2 DEFAULT CHARSET = utf8mb4 COLLATE = utf8mb4_unicode_ci

CREATE TABLE `countries_tb` (
  `country_id` int NOT NULL,
  `country_name` varchar(255) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `country_population` int NOT NULL DEFAULT '0',
  `country_plastic_consumption` decimal(15, 2) NOT NULL DEFAULT '0.00',
  `per_capita_consumption` decimal(15, 2) NOT NULL DEFAULT '0.00',
  `country_code` varchar(5) COLLATE utf8mb4_unicode_ci NOT NULL,
  `country_language` varchar(255) COLLATE utf8mb4_unicode_ci NOT NULL,
  `country_continent` varchar(100) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `iso_alpha_2` char(2) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `iso_alpha_3` char(3) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `currency_code` char(3) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `time_zone` varchar(100) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `capital_city` varchar(255) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `official_languages` text COLLATE utf8mb4_unicode_ci,
  `internet_domain` varchar(10) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `calling_code` varchar(10) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `population_density` decimal(15, 2) DEFAULT NULL,
  `area_sq_km` decimal(15, 2) DEFAULT NULL,
  `gdp` decimal(15, 2) DEFAULT NULL,
  `per_capita_data_year` year DEFAULT NULL,
  `continent_code` varchar(5) COLLATE utf8mb4_unicode_ci NOT NULL,
  PRIMARY KEY (`country_id`),
  KEY `idx_countries_code` (`country_code`)
) ENGINE = InnoDB DEFAULT CHARSET = utf8mb4 COLLATE = utf8mb4_unicode_ci

CREATE TABLE `device_keys_tb` (
  `device_key_id` bigint unsigned NOT NULL AUTO_INCREMENT,
  `device_id` int NOT NULL,
  `key_hash` char(64) COLLATE utf8mb4_unicode_ci NOT NULL,
  `label` varchar(255) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `revoked_at` datetime DEFAULT NULL,
  PRIMARY KEY (`device_key_id`),
  UNIQUE KEY `uniq_key_hash` (`key_hash`),
  KEY `idx_device_keys_device` (`device_id`),
  KEY `idx_device_keys_revoked` (`revoked_at`),
  CONSTRAINT `fk_device_keys_device` FOREIGN KEY (`device_id`) REFERENCES `devices_tb` (`device_id`) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE = InnoDB AUTO_INCREMENT = 2 DEFAULT CHARSET = utf8mb4 COLLATE = utf8mb4_unicode_ci


CREATE TABLE `devices_tb` (
  `device_id` int NOT NULL AUTO_INCREMENT,
  `device_uid` varchar(64) COLLATE utf8mb4_unicode_ci NOT NULL,
  `home_id` int DEFAULT NULL,
  `room_id` int DEFAULT NULL,
  `claimed_by_buwana_id` int DEFAULT NULL,
  `device_name` varchar(255) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `device_type` varchar(64) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT 'pico_w',
  `firmware_version` varchar(64) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `status` enum('active', 'disabled', 'retired') COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT 'active',
  `last_seen_at` datetime DEFAULT NULL,
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`device_id`),
  UNIQUE KEY `uniq_devices_uid` (`device_uid`),
  KEY `idx_devices_home` (`home_id`),
  KEY `idx_devices_room` (`room_id`),
  KEY `idx_devices_claimed` (`claimed_by_buwana_id`),
  KEY `idx_devices_last_seen` (`last_seen_at`),
  CONSTRAINT `fk_devices_claimed_by` FOREIGN KEY (`claimed_by_buwana_id`) REFERENCES `users_tb` (`buwana_id`) ON DELETE SET NULL ON UPDATE CASCADE,
  CONSTRAINT `fk_devices_home` FOREIGN KEY (`home_id`) REFERENCES `homes_tb` (`home_id`) ON DELETE SET NULL ON UPDATE CASCADE,
  CONSTRAINT `fk_devices_room` FOREIGN KEY (`room_id`) REFERENCES `rooms_tb` (`room_id`) ON DELETE SET NULL ON UPDATE CASCADE
) ENGINE = InnoDB AUTO_INCREMENT = 2 DEFAULT CHARSET = utf8mb4 COLLATE = utf8mb4_unicode_ci


CREATE TABLE `home_memberships_tb` (
  `home_id` int NOT NULL,
  `buwana_id` int NOT NULL,
  `role` enum('owner', 'admin', 'member', 'viewer') COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT 'member',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`home_id`, `buwana_id`),
  KEY `idx_home_memberships_user` (`buwana_id`),
  CONSTRAINT `fk_home_memberships_home` FOREIGN KEY (`home_id`) REFERENCES `homes_tb` (`home_id`) ON DELETE CASCADE ON UPDATE CASCADE,
  CONSTRAINT `fk_home_memberships_user` FOREIGN KEY (`buwana_id`) REFERENCES `users_tb` (`buwana_id`) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE = InnoDB DEFAULT CHARSET = utf8mb4 COLLATE = utf8mb4_unicode_ci

CREATE TABLE `homes_tb` (
  `home_id` int NOT NULL AUTO_INCREMENT,
  `owner_buwana_id` int NOT NULL,
  `home_name` varchar(255) COLLATE utf8mb4_unicode_ci NOT NULL,
  `time_zone` varchar(50) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `privacy_level` enum('private', 'shared_link', 'community', 'public') COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT 'private',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`home_id`),
  KEY `idx_homes_owner` (`owner_buwana_id`),
  CONSTRAINT `fk_homes_owner` FOREIGN KEY (`owner_buwana_id`) REFERENCES `users_tb` (`buwana_id`) ON DELETE RESTRICT ON UPDATE CASCADE
) ENGINE = InnoDB AUTO_INCREMENT = 2 DEFAULT CHARSET = utf8mb4 COLLATE = utf8mb4_unicode_ci

CREATE TABLE `languages_tb` (
  `language_id` varchar(11) COLLATE utf8mb4_unicode_ci NOT NULL,
  `language_name_en` varchar(255) COLLATE utf8mb4_unicode_ci NOT NULL,
  `language_name_id` varchar(255) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `language_name_fr` varchar(255) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `language_name_es` varchar(255) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `languages_native_name` varchar(255) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `lang_region` varchar(10) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `language_code` varchar(10) COLLATE utf8mb4_unicode_ci NOT NULL,
  `country_code` varchar(2) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `language_active` tinyint(1) DEFAULT '1',
  `text_direction` enum('LTR', 'RTL') COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT 'LTR',
  `plural_forms` varchar(255) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `date_format` varchar(20) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `time_format` varchar(20) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `currency_code` varchar(10) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `created_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `locale` varchar(10) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `fallback_lang_id` varchar(11) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  PRIMARY KEY (`language_id`),
  KEY `idx_languages_active` (`language_active`),
  KEY `fk_languages_fallback` (`fallback_lang_id`),
  CONSTRAINT `fk_languages_fallback` FOREIGN KEY (`fallback_lang_id`) REFERENCES `languages_tb` (`language_id`) ON DELETE SET NULL ON UPDATE CASCADE
) ENGINE = InnoDB DEFAULT CHARSET = utf8mb4 COLLATE = utf8mb4_unicode_ci

CREATE TABLE `rooms_tb` (
  `room_id` int NOT NULL AUTO_INCREMENT,
  `home_id` int NOT NULL,
  `room_name` varchar(255) COLLATE utf8mb4_unicode_ci NOT NULL,
  `floor` varchar(64) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `notes` text COLLATE utf8mb4_unicode_ci,
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`room_id`),
  UNIQUE KEY `uniq_rooms_home_name` (`home_id`, `room_name`),
  KEY `idx_rooms_home` (`home_id`),
  CONSTRAINT `fk_rooms_home` FOREIGN KEY (`home_id`) REFERENCES `homes_tb` (`home_id`) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE = InnoDB AUTO_INCREMENT = 3 DEFAULT CHARSET = utf8mb4 COLLATE = utf8mb4_unicode_ci


CREATE TABLE `rooms_tb` (
  `room_id` int NOT NULL AUTO_INCREMENT,
  `home_id` int NOT NULL,
  `room_name` varchar(255) COLLATE utf8mb4_unicode_ci NOT NULL,
  `floor` varchar(64) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `notes` text COLLATE utf8mb4_unicode_ci,
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`room_id`),
  UNIQUE KEY `uniq_rooms_home_name` (`home_id`, `room_name`),
  KEY `idx_rooms_home` (`home_id`),
  CONSTRAINT `fk_rooms_home` FOREIGN KEY (`home_id`) REFERENCES `homes_tb` (`home_id`) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE = InnoDB AUTO_INCREMENT = 3 DEFAULT CHARSET = utf8mb4 COLLATE = utf8mb4_unicode_ci

CREATE TABLE `telemetry_readings_tb` (
  `telemetry_id` bigint unsigned NOT NULL AUTO_INCREMENT,
  `device_id` int NOT NULL,
  `recorded_at` datetime NOT NULL,
  `received_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `lat` decimal(10, 8) DEFAULT NULL,
  `lon` decimal(11, 8) DEFAULT NULL,
  `alt_m` decimal(8, 2) DEFAULT NULL,
  `values_json` json NOT NULL,
  `confidence_json` json DEFAULT NULL,
  `flags_json` json DEFAULT NULL,
  PRIMARY KEY (`telemetry_id`),
  UNIQUE KEY `uniq_device_recorded` (`device_id`, `recorded_at`),
  KEY `idx_telemetry_recorded` (`recorded_at`),
  KEY `idx_telemetry_received` (`received_at`),
  CONSTRAINT `fk_telemetry_device` FOREIGN KEY (`device_id`) REFERENCES `devices_tb` (`device_id`) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE = InnoDB AUTO_INCREMENT = 2284 DEFAULT CHARSET = utf8mb4 COLLATE = utf8mb4_unicode_ci

CREATE TABLE `users_tb` (
  `buwana_id` int NOT NULL,
  `open_id` varchar(255) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `username` varchar(255) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `first_name` varchar(255) COLLATE utf8mb4_unicode_ci NOT NULL,
  `last_name` varchar(255) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `full_name` varchar(255) COLLATE utf8mb4_unicode_ci NOT NULL,
  `email` varchar(100) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `account_status` varchar(100) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `created_at` datetime DEFAULT NULL,
  `role` varchar(255) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT 'user',
  `gea_status` varchar(255) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT 'null',
  `terms_of_service` tinyint(1) NOT NULL DEFAULT '0',
  `notes` text COLLATE utf8mb4_unicode_ci,
  `flagged` tinyint(1) NOT NULL DEFAULT '0',
  `suspended` tinyint(1) NOT NULL DEFAULT '0',
  `profile_pic` varchar(255) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT 'null',
  `country_id` int DEFAULT NULL,
  `language_id` varchar(11) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT 'en',
  `earthen_newsletter_join` tinyint(1) DEFAULT '1',
  `birth_date` date DEFAULT NULL,
  `deleteable` tinyint(1) NOT NULL DEFAULT '1',
  `watershed_id` int DEFAULT NULL,
  `continent_code` varchar(5) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `location_full` varchar(254) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `location_watershed` varchar(254) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `location_lat` decimal(10, 8) DEFAULT NULL,
  `location_long` decimal(11, 8) DEFAULT NULL,
  `community_id` int DEFAULT NULL,
  `earthling_emoji` varchar(4) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `time_zone` varchar(50) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT 'Etc/GMT',
  PRIMARY KEY (`buwana_id`),
  UNIQUE KEY `uniq_users_open_id` (`open_id`),
  UNIQUE KEY `uniq_users_email` (`email`),
  KEY `idx_users_username` (`username`),
  KEY `idx_users_country` (`country_id`),
  KEY `idx_users_language` (`language_id`),
  KEY `idx_users_watershed` (`watershed_id`),
  KEY `idx_users_community` (`community_id`),
  CONSTRAINT `fk_users_community` FOREIGN KEY (`community_id`) REFERENCES `communities_tb` (`community_id`) ON DELETE SET NULL ON UPDATE CASCADE,
  CONSTRAINT `fk_users_country` FOREIGN KEY (`country_id`) REFERENCES `countries_tb` (`country_id`) ON DELETE SET NULL ON UPDATE CASCADE,
  CONSTRAINT `fk_users_language` FOREIGN KEY (`language_id`) REFERENCES `languages_tb` (`language_id`) ON DELETE RESTRICT ON UPDATE CASCADE,
  CONSTRAINT `fk_users_watershed` FOREIGN KEY (`watershed_id`) REFERENCES `watersheds_tb` (`watershed_id`) ON DELETE SET NULL ON UPDATE CASCADE
) ENGINE = InnoDB DEFAULT CHARSET = utf8mb4 COLLATE = utf8mb4_unicode_ci

CREATE TABLE `watersheds_tb` (
  `watershed_id` int NOT NULL,
  `watershed_name` varchar(255) COLLATE utf8mb4_unicode_ci NOT NULL,
  `watershed_name_en` varchar(255) COLLATE utf8mb4_unicode_ci NOT NULL,
  `watershed_name_fr` varchar(255) COLLATE utf8mb4_unicode_ci NOT NULL,
  `watershed_name_es` varchar(255) COLLATE utf8mb4_unicode_ci NOT NULL,
  `watershed_name_id` varchar(255) COLLATE utf8mb4_unicode_ci NOT NULL,
  `continent_code` varchar(5) COLLATE utf8mb4_unicode_ci NOT NULL,
  `area_sq_km` decimal(15, 2) DEFAULT NULL,
  `main_rivers` text COLLATE utf8mb4_unicode_ci,
  `population` int DEFAULT NULL,
  `description` text COLLATE utf8mb4_unicode_ci,
  `average_rainfall_mm` decimal(8, 2) DEFAULT NULL,
  `basin_type` enum(
    'closed basin',
    'river basin',
    'lake basin',
    'glacier basin',
    'sea basin',
    'ocean basin'
  ) COLLATE utf8mb4_unicode_ci DEFAULT 'river basin',
  `elevation_range_m` varchar(50) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `biodiversity_index` decimal(5, 2) DEFAULT NULL,
  `species_richness` int DEFAULT NULL,
  `species_evenness` decimal(5, 2) DEFAULT NULL,
  `simpsons_index` decimal(5, 2) DEFAULT NULL,
  `shannon_wiener_index` decimal(5, 2) DEFAULT NULL,
  PRIMARY KEY (`watershed_id`),
  KEY `idx_watersheds_continent` (`continent_code`)
) ENGINE = InnoDB DEFAULT CHARSET = utf8mb4 COLLATE = utf8mb4_unicode_ci

