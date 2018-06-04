# The Secret File Guide
There is a file in this project that contains many of constant values, such as server and method information.    
Originally this project has a secret file of a file named Constants.swift.    
Currently the Constants.swift file is ignored and not uploaded to Github.    
This document is a secret file guide for those who clone and run this project.    

### File content template
```{.swift}
//
//  Secret.swift
//  ProjectName
//
//  Created by User on 2018. 6. 4..
//  Copyright © 2018 Apple. All rights reserved.
//

import Foundation

// URLs
let BASE_URL = ""
let GOOGLE_LOGIN_URL = ""
let MICROSOFT_LOGIN_URL = ""
let REQUEST_SUFFIX = ""
let OBJECT_SUFFIX = ""
let PRIVACY_POLICY_URL = ""
let IKEA_KOREA_BASE_URL = ""
let IKEA_PRODUCT_PREFIX = ""

// User Defaults
let USER_ID = ""
let LOGGED_IN_KEY = ""
let USER_EMAIL = ""

// DB Methods
let GET_USER_INFO = ""
let GET_OBJECTS = ""
let GET_USER_SAVES = ""
let SAVE_DATA = ""
let EDIT_SAVE_DATA_TITLE = ""

// Notification Constants
let NOTIF_USER_DATA_LOADED = Notification.Name("")
let NOTIF_SET_INFO_RM_BUTTON = Notification.Name("")
let NOTIF_UNSET_INFO_RM_BUTTON = Notification.Name("")
let NOTIF_SHOW_MESSAGE = Notification.Name("")
let NOTIF_SHOW_SAVES = Notification.Name("")

// Closure
typealias CompletionHandler = (_ Success: Bool) -> ()

// Headers
let JSON_ENCODE_HEADER = [
    "Content-Type": "application/json; charset=utf-8"
]
let URL_ENCODE_HEADER = [
    "Content-Type": "application/x-www-form-urlencoded; charset=utf-8"
]

// Image URLs
let MICROSOFT_PROFILE_IMAGE_BASE_REQUEST_URL_PREFIX = ""
let MICROSOFT_PROFILE_IMAGE_BASE_REQUEST_URL_SUFFIX = ""
let MICROSOFT_LOGO_URL = "https://img-prod-cms-rt-microsoft-com.akamaized.net/cms/api/am/imageFileData/RE1Mu3b?ver=5c31"
let GOOGLE_LOGO_URL = "https://www.google.co.kr/images/branding/googlelogo/2x/googlelogo_color_120x44dp.png"

// Default Profile Image
let DEFAULT_PROFILE_IMAGE_NAME = ""
```

## Korean Description
이 프로젝트에는 서버와 메소드 정보 등 여러 상수값들이 집합되어있는 파일이 있습니다.    
원래 이 프로젝트에는 Constants.swift 라는 이름의 파일의 비밀 파일이 있습니다.    
현재 Constants.swift 파일은 ignore 처리되어 Github에는 업로드되지 않습니다.    
이 문서는 이 프로젝트를 clone해서 구동해보실 분들을 위한 비밀 파일 가이드입니다.    


### 파일 내용 템플릿
```{.swift}
//
//  Secret.swift
//  ProjectName
//
//  Created by User on 2018. 6. 4..
//  Copyright © 2018 Apple. All rights reserved.
//

import Foundation

// URLs
let BASE_URL = ""
let GOOGLE_LOGIN_URL = ""
let MICROSOFT_LOGIN_URL = ""
let REQUEST_SUFFIX = ""
let OBJECT_SUFFIX = ""
let PRIVACY_POLICY_URL = ""
let IKEA_KOREA_BASE_URL = ""
let IKEA_PRODUCT_PREFIX = ""

// User Defaults
let USER_ID = ""
let LOGGED_IN_KEY = ""
let USER_EMAIL = ""

// DB Methods
let GET_USER_INFO = ""
let GET_OBJECTS = ""
let GET_USER_SAVES = ""
let SAVE_DATA = ""
let EDIT_SAVE_DATA_TITLE = ""

// Notification Constants
let NOTIF_USER_DATA_LOADED = Notification.Name("")
let NOTIF_SET_INFO_RM_BUTTON = Notification.Name("")
let NOTIF_UNSET_INFO_RM_BUTTON = Notification.Name("")
let NOTIF_SHOW_MESSAGE = Notification.Name("")
let NOTIF_SHOW_SAVES = Notification.Name("")

// Closure
typealias CompletionHandler = (_ Success: Bool) -> ()

// Headers
let JSON_ENCODE_HEADER = [
    "Content-Type": "application/json; charset=utf-8"
]
let URL_ENCODE_HEADER = [
    "Content-Type": "application/x-www-form-urlencoded; charset=utf-8"
]

// Image URLs
let MICROSOFT_PROFILE_IMAGE_BASE_REQUEST_URL_PREFIX = ""
let MICROSOFT_PROFILE_IMAGE_BASE_REQUEST_URL_SUFFIX = ""
let MICROSOFT_LOGO_URL = "https://img-prod-cms-rt-microsoft-com.akamaized.net/cms/api/am/imageFileData/RE1Mu3b?ver=5c31"
let GOOGLE_LOGO_URL = "https://www.google.co.kr/images/branding/googlelogo/2x/googlelogo_color_120x44dp.png"

// Default Profile Image
let DEFAULT_PROFILE_IMAGE_NAME = ""
```