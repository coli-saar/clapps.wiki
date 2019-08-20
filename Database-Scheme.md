The clapps database needs to contain tables of the following form and content.

## Applications

```
CREATE TABLE `applications` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `code` varchar(100) DEFAULT NULL,
  `firstname` varchar(200) DEFAULT NULL,
  `lastname` varchar(200) DEFAULT NULL,
  `birthday` datetime DEFAULT NULL,
  `application_time` datetime DEFAULT NULL,
  `level` varchar(200) DEFAULT NULL,
  `disability` tinyint(1) DEFAULT NULL,
  `nationality` varchar(2) DEFAULT NULL,
  `email` varchar(200) DEFAULT NULL,
  `affiliation` varchar(200) DEFAULT NULL,
  `aff_city` varchar(200) DEFAULT NULL,
  `aff_country` varchar(2) DEFAULT NULL,
  `status` int(4) DEFAULT '0',
  `comments` text,
  `source` text,
  PRIMARY KEY (`id`),
  KEY `code` (`code`)
) DEFAULT CHARSET=utf8;
```


## Countries

```
CREATE TABLE `countries` (
  `id` int(11) DEFAULT NULL,
  `code` char(2) DEFAULT NULL,
  `name_en` varchar(100) DEFAULT NULL,
  `name_fr` varchar(100) DEFAULT NULL
) DEFAULT CHARSET=latin1;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `countries`
--

LOCK TABLES `countries` WRITE;
/*!40000 ALTER TABLE `countries` DISABLE KEYS */;
INSERT INTO `countries` VALUES (350,'AF','Afghanistan','Afghanistan'),(351,'AX','Åland Islands','Îles d\'Åland'),(352,'AL','Albania','Albanie'),(353,'DZ','Algeria','Algérie'),(354,'AS','American Samoa','Samoa américaine'),(355,'AD','Andorra','Andorre'),(356,'AO','Angola','Angola'),(357,'AI','Anguilla','Anguilla'),(358,'AQ','Antarctica','Antarctique'),(359,'AG','Antigua and Barbuda','Antigua-et-Barbuda'),(360,'AR','Argentina','Argentine'),(361,'AM','Armenia','Arménie'),(362,'AW','Aruba','Aruba'),(363,'AU','Australia','Australie'),(364,'AT','Austria','Autriche'),(365,'AZ','Azerbaijan','Azerbaïdjan'),(366,'BS','Bahamas','Bahamas'),(367,'BH','Bahrain','Bahreïn'),(368,'BD','Bangladesh','Bangladesh'),(369,'BB','Barbados','Barbade'),(370,'BY','Belarus','Bélarus'),(371,'BE','Belgium','Belgique'),(372,'BZ','Belize','Belize'),(373,'BJ','Benin','Bénin'),(374,'BM','Bermuda','Bermudes'),(375,'BT','Bhutan','Bhoutan'),(376,'BO','Bolivia','Bolivie'),(377,'BA','Bosnia and Herzegovina','Bosnie-Herzégovine'),(378,'BW','Botswana','Botswana'),(379,'BV','Bouvet Island','Île Bouvet'),(380,'BR','Brazil','Brésil'),(381,'IO','British Indian Ocean Territory','Territoire britannique de l\'océan Indien'),(382,'BN','Brunei Darussalam','Brunei Darussalam'),(383,'BG','Bulgaria','Bulgarie'),(384,'BF','Burkina Faso','Burkina Faso'),(385,'BI','Burundi','Burundi'),(386,'KH','Cambodia','Cambodge'),(387,'CM','Cameroon','Cameroun'),(388,'CA','Canada','Canada'),(389,'CV','Cape Verde','Cap-Vert'),(390,'BQ','Caribbean Netherlands ','Pays-Bas caribéens'),(391,'KY','Cayman Islands','Îles Caïmans'),(392,'CF','Central African Republic','République centrafricaine'),(393,'TD','Chad','Tchad'),(394,'CL','Chile','Chili'),(395,'CN','China','Chine'),(396,'CX','Christmas Island','Île Christmas'),(397,'CC','Cocos (Keeling) Islands','Îles Cocos (Keeling)'),(398,'CO','Colombia','Colombie'),(399,'KM','Comoros','Comores'),(400,'CG','Congo','Congo'),(401,'CD','Congo, Democratic Republic of','Congo, République démocratique du'),(402,'CK','Cook Islands','Îles Cook'),(403,'CR','Costa Rica','Costa Rica'),(404,'CI','Côte d\'Ivoire','Côte d\'Ivoire'),(405,'HR','Croatia','Croatie'),(406,'CU','Cuba','Cuba'),(407,'CW','Curaçao','Curaçao'),(408,'CY','Cyprus','Chypre'),(409,'CZ','Czech Republic','République tchèque'),(410,'DK','Denmark','Danemark'),(411,'DJ','Djibouti','Djibouti'),(412,'DM','Dominica','Dominique'),(413,'DO','Dominican Republic','République dominicaine'),(414,'EC','Ecuador','Équateur'),(415,'EG','Egypt','Égypte'),(416,'SV','El Salvador','El Salvador'),(417,'GQ','Equatorial Guinea','Guinée équatoriale'),(418,'ER','Eritrea','Érythrée'),(419,'EE','Estonia','Estonie'),(420,'ET','Ethiopia','Éthiopie'),(421,'FK','Falkland Islands','Îles Malouines'),(422,'FO','Faroe Islands','Îles Féroé'),(423,'FJ','Fiji','Fidji'),(424,'FI','Finland','Finlande'),(425,'FR','France','France'),(426,'GF','French Guiana','Guyane française'),(427,'PF','French Polynesia','Polynésie française'),(428,'TF','French Southern Territories','Terres australes françaises'),(429,'GA','Gabon','Gabon'),(430,'GM','Gambia','Gambie'),(431,'GE','Georgia','Géorgie'),(432,'DE','Germany','Allemagne'),(433,'GH','Ghana','Ghana'),(434,'GI','Gibraltar','Gibraltar'),(435,'GR','Greece','Grèce'),(436,'GL','Greenland','Groenland'),(437,'GD','Grenada','Grenade'),(438,'GP','Guadeloupe','Guadeloupe'),(439,'GU','Guam','Guam'),(440,'GT','Guatemala','Guatemala'),(441,'GG','Guernsey','Guernesey'),(442,'GN','Guinea','Guinée'),(443,'GW','Guinea-Bissau','Guinée-Bissau'),(444,'GY','Guyana','Guyana'),(445,'HT','Haiti','Haïti'),(446,'HM','Heard and McDonald Islands','Îles Heard et McDonald'),(447,'HN','Honduras','Honduras'),(448,'HK','Hong Kong','Hong Kong'),(449,'HU','Hungary','Hongrie'),(450,'IS','Iceland','Islande'),(451,'IN','India','Inde'),(452,'ID','Indonesia','Indonésie'),(453,'IR','Iran','Iran'),(454,'IQ','Iraq','Irak'),(455,'IE','Ireland','Irlande'),(456,'IM','Isle of Man','Île de Man'),(457,'IL','Israel','Israël'),(458,'IT','Italy','Italie'),(459,'JM','Jamaica','Jamaïque'),(460,'JP','Japan','Japon'),(461,'JE','Jersey','Jersey'),(462,'JO','Jordan','Jordanie'),(463,'KZ','Kazakhstan','Kazakhstan'),(464,'KE','Kenya','Kenya'),(465,'KI','Kiribati','Kiribati'),(466,'KW','Kuwait','Koweït'),(467,'KG','Kyrgyzstan','Kirghizistan'),(468,'LA','Lao People\'s Democratic Republic','Laos'),(469,'LV','Latvia','Lettonie'),(470,'LB','Lebanon','Liban'),(471,'LS','Lesotho','Lesotho'),(472,'LR','Liberia','Libéria'),(473,'LY','Libya','Libye'),(474,'LI','Liechtenstein','Liechtenstein'),(475,'LT','Lithuania','Lituanie'),(476,'LU','Luxembourg','Luxembourg'),(477,'MO','Macau','Macao'),(478,'MK','Macedonia','Macédoine'),(479,'MG','Madagascar','Madagascar'),(480,'MW','Malawi','Malawi'),(481,'MY','Malaysia','Malaisie'),(482,'MV','Maldives','Maldives'),(483,'ML','Mali','Mali'),(484,'MT','Malta','Malte'),(485,'MH','Marshall Islands','Îles Marshall'),(486,'MQ','Martinique','Martinique'),(487,'MR','Mauritania','Mauritanie'),(488,'MU','Mauritius','Maurice'),(489,'YT','Mayotte','Mayotte'),(490,'MX','Mexico','Mexique'),(491,'FM','Micronesia, Federated States of','Micronésie, États fédérés de'),(492,'MD','Moldova','Moldavie'),(493,'MC','Monaco','Monaco'),(494,'MN','Mongolia','Mongolie'),(495,'ME','Montenegro','Monténégro'),(496,'MS','Montserrat','Montserrat'),(497,'MA','Morocco','Maroc'),(498,'MZ','Mozambique','Mozambique'),(499,'MM','Myanmar','Myanmar'),(500,'NA','Namibia','Namibie'),(501,'NR','Nauru','Nauru'),(502,'NP','Nepal','Népal'),(503,'NL','Netherlands','Pays-Bas'),(504,'NC','New Caledonia','Nouvelle-Calédonie'),(505,'NZ','New Zealand','Nouvelle-Zélande'),(506,'NI','Nicaragua','Nicaragua'),(507,'NE','Niger','Niger'),(508,'NG','Nigeria','Nigeria'),(509,'NU','Niue','Niue'),(510,'NF','Norfolk Island','Île Norfolk'),(511,'KP','North Korea','Corée du Nord'),(512,'MP','Northern Mariana Islands','Mariannes du Nord'),(513,'NO','Norway','Norvège'),(514,'OM','Oman','Oman'),(515,'PK','Pakistan','Pakistan'),(516,'PW','Palau','Palau'),(517,'PS','Palestine, State of','Palestine'),(518,'PA','Panama','Panama'),(519,'PG','Papua New Guinea','Papouasie-Nouvelle-Guinée'),(520,'PY','Paraguay','Paraguay'),(521,'PE','Peru','Pérou'),(522,'PH','Philippines','Philippines'),(523,'PN','Pitcairn','Pitcairn'),(524,'PL','Poland','Pologne'),(525,'PT','Portugal','Portugal'),(526,'PR','Puerto Rico','Puerto Rico'),(527,'QA','Qatar','Qatar'),(528,'RE','Réunion','Réunion'),(529,'RO','Romania','Roumanie'),(530,'RU','Russian Federation','Russie'),(531,'RW','Rwanda','Rwanda'),(532,'BL','Saint Barthélemy','Saint-Barthélemy'),(533,'SH','Saint Helena','Sainte-Hélène'),(534,'KN','Saint Kitts and Nevis','Saint-Kitts-et-Nevis'),(535,'LC','Saint Lucia','Sainte-Lucie'),(536,'VC','Saint Vincent and the Grenadines','Saint-Vincent-et-les-Grenadines'),(537,'MF','Saint-Martin (France)','Saint-Martin (France)'),(538,'WS','Samoa','Samoa'),(539,'SM','San Marino','Saint-Marin'),(540,'ST','Sao Tome and Principe','Sao Tomé-et-Principe'),(541,'SA','Saudi Arabia','Arabie saoudite'),(542,'SN','Senegal','Sénégal'),(543,'RS','Serbia','Serbie'),(544,'SC','Seychelles','Seychelles'),(545,'SL','Sierra Leone','Sierra Leone'),(546,'SG','Singapore','Singapour'),(547,'SX','Sint Maarten (Dutch part)','Saint-Martin (Pays-Bas)'),(548,'SK','Slovakia','Slovaquie'),(549,'SI','Slovenia','Slovénie'),(550,'SB','Solomon Islands','Îles Salomon'),(551,'SO','Somalia','Somalie'),(552,'ZA','South Africa','Afrique du Sud'),(553,'GS','South Georgia and the South Sandwich Islands','Géorgie du Sud et les îles Sandwich du Sud'),(554,'KR','South Korea','Corée du Sud'),(555,'SS','South Sudan','Soudan du Sud'),(556,'ES','Spain','Espagne'),(557,'LK','Sri Lanka','Sri Lanka'),(558,'PM','St. Pierre and Miquelon','Saint-Pierre-et-Miquelon'),(559,'SD','Sudan','Soudan'),(560,'SR','Suriname','Suriname'),(561,'SJ','Svalbard and Jan Mayen Islands','Svalbard et île de Jan Mayen'),(562,'SZ','Swaziland','Swaziland'),(563,'SE','Sweden','Suède'),(564,'CH','Switzerland','Suisse'),(565,'SY','Syria','Syrie'),(566,'TW','Taiwan','Taïwan'),(567,'TJ','Tajikistan','Tadjikistan'),(568,'TZ','Tanzania','Tanzanie'),(569,'TH','Thailand','Thaïlande'),(570,'TL','Timor-Leste','Timor-Leste'),(571,'TG','Togo','Togo'),(572,'TK','Tokelau','Tokelau'),(573,'TO','Tonga','Tonga'),(574,'TT','Trinidad and Tobago','Trinité-et-Tobago'),(575,'TN','Tunisia','Tunisie'),(576,'TR','Turkey','Turquie'),(577,'TM','Turkmenistan','Turkménistan'),(578,'TC','Turks and Caicos Islands','Îles Turks et Caicos'),(579,'TV','Tuvalu','Tuvalu'),(580,'UG','Uganda','Ouganda'),(581,'UA','Ukraine','Ukraine'),(582,'AE','United Arab Emirates','Émirats arabes unis'),(583,'GB','United Kingdom','Royaume-Uni'),(584,'UM','United States Minor Outlying Islands','Îles mineures éloignées des États-Unis'),(585,'US','United States','États-Unis'),(586,'UY','Uruguay','Uruguay'),(587,'UZ','Uzbekistan','Ouzbékistan'),(588,'VU','Vanuatu','Vanuatu'),(589,'VA','Vatican','Vatican'),(590,'VE','Venezuela','Venezuela'),(591,'VN','Vietnam','Vietnam'),(592,'VG','Virgin Islands (British)','Îles Vierges britanniques'),(593,'VI','Virgin Islands (U.S.)','Îles Vierges américaines'),(594,'WF','Wallis and Futuna Islands','Îles Wallis-et-Futuna'),(595,'EH','Western Sahara','Sahara Occidental'),(596,'YE','Yemen','Yémen'),(597,'ZM','Zambia','Zambie'),(598,'ZW','Zimbabwe','Zimbabwe');
```

## Degrees

```
CREATE TABLE `degrees` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `app_id` int(11) DEFAULT NULL,
  `university` varchar(200) DEFAULT NULL,
  `city` varchar(200) DEFAULT NULL,
  `country` varchar(2) DEFAULT NULL,
  `degree` varchar(200) DEFAULT NULL,
  `subject` varchar(200) DEFAULT NULL,
  `year` int(11) DEFAULT NULL,
  PRIMARY KEY (`id`)
) DEFAULT CHARSET=utf8;
```


## Letters

```
CREATE TABLE `letters` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `app_id` int(11) DEFAULT NULL,
  `name` varchar(200) DEFAULT NULL,
  `email` varchar(200) DEFAULT NULL,
  `affiliation` varchar(200) DEFAULT NULL,
  PRIMARY KEY (`id`)
) DEFAULT CHARSET=utf8;
```


