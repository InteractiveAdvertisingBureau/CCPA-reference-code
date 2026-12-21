# CCPA-reference-code
Public workspace for CCPA publisher code dev

File usprivacy-string.js
    Implements class UsprivacyString

    The class contains the methods to get/set the usprivacy string 
    and a method to get the current version.
    
    The usprivacy string as the format: ”vnol” where
    v = version (int)
    n = Notice Given (char)
    o = OptedOut (char)
    l = Lspact (char)
    
    Example: “1YYY” Version 1, Notice given, Opted out, under Lspact.
    
    Default is null.

File uspapi.js
    Implements the IAB tech lab U.S. Privacy API reference implementation

    __uspapi("getuspdata", version, callback)

    getuspdata will return the uspdata object { version, uspstring }
    version supported (needs to be set to 1 for v1)
    callback function returns uspdata object and success, success is either true of false.

index.html
    Simple reference implementation using U.S. Privacy API
    Set param lspact=0 to set yourself as a none signatory
    Note: this sample sets the cookie as a first party and secure. You will need HTTPS to get this to work. For debugging you can set the URL param debug=1 to make it work on HTTP, like http://localhost.

index.html
    Simple HTML to test all the API return calls

README.md
    This document

Build notes:
To build you need NPM. 
Run npm install to install npm. 

Run npm run build:dev to build dev 
Run npm start to build dev and start the web browser, loading the index.html.

Currently only tested within dev and on Chrome.

**Disclaimer**

THE STANDARDS, THE SPECIFICATIONS, THE MEASUREMENT GUIDELINES, AND ANY OTHER MATERIALS OR SERVICES PROVIDED TO OR USED BY YOU HEREUNDER (THE "PRODUCTS AND SERVICES") ARE PROVIDED "AS IS" AND "AS AVAILABLE," AND IAB TECHNOLOGY LABORATORY, INC. ("TECH LAB") MAKES NO WARRANTY WITH RESPECT TO THE SAME AND HEREBY DISCLAIMS ANY AND ALL EXPRESS, IMPLIED, OR STATUTORY WARRANTIES, INCLUDING, WITHOUT LIMITATION, ANY WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, AVAILABILITY, ERROR-FREE OR UNINTERRUPTED OPERATION, AND ANY WARRANTIES ARISING FROM A COURSE OF DEALING, COURSE OF PERFORMANCE, OR USAGE OF TRADE. TO THE EXTENT THAT TECH LAB MAY NOT AS A MATTER OF APPLICABLE LAW DISCLAIM ANY IMPLIED WARRANTY, THE SCOPE AND DURATION OF SUCH WARRANTY WILL BE THE MINIMUM PERMITTED UNDER SUCH LAW. THE PRODUCTS AND SERVICES DO NOT CONSTITUTE BUSINESS OR LEGAL ADVICE. TECH LAB DOES NOT WARRANT THAT THE PRODUCTS AND SERVICES PROVIDED TO OR USED BY YOU HEREUNDER SHALL CAUSE YOU AND/OR YOUR PRODUCTS OR SERVICES TO BE IN COMPLIANCE WITH ANY APPLICABLE LAWS, REGULATIONS, OR SELF-REGULATORY FRAMEWORKS, AND YOU ARE SOLELY RESPONSIBLE FOR COMPLIANCE WITH THE SAME, INCLUDING, BUT NOT LIMITED TO, DATA PROTECTION LAWS, SUCH AS THE PERSONAL INFORMATION PROTECTION AND ELECTRONIC DOCUMENTS ACT (CANADA), THE DATA PROTECTION DIRECTIVE (EU), THE E-PRIVACY DIRECTIVE (EU), THE GENERAL DATA PROTECTION REGULATION (EU), AND THE E-PRIVACY REGULATION (EU) AS AND WHEN THEY BECOME EFFECTIVE
