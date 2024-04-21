### Bug Report Documentation

#### Error: SyntaxError: Unexpected end of input

- **Description**: The error indicates an unexpected end of input, usually caused by a missing closing bracket, parenthesis, or curly brace in the code.
- **Expected Behavior**: The code should be properly formatted with all syntax elements closed.
- **Actual Behavior**: The error occurred due to an unexpected end of input in the code.

#### Resolution:

- Reformatted API call and redistributed roles.
- Final function:

```javascript
const getToken = async () => {
    // Code for fetching token
};
getToken();
```

#### Warning: Invariant Violation: "main" has not been registered.

- **Description**: This warning indicates that the "main" component has not been registered properly. It may occur due to incorrect configuration or missing imports.
- **Expected Behavior**: The "main" component should be registered correctly.
- **Actual Behavior**: The warning appeared due to the "main" component not being registered.

#### Resolution:

- Added the missing import for the React component.
- Final import call:

```javascript
import React, { useState, useEffect } from 'react';
import AsyncStorage from '@react-native-async-storage/async-storage';
```

#### Error: Error fetching user info: [Error: Error fetching user info: Error fetching profile picture: Bad URI]

- **Description**: This error occurred during the process of fetching user information due to a bad URI for the profile picture.
- **Expected Behavior**: User information should be fetched without errors.
- **Actual Behavior**: The error occurred due to a bad URI for the profile picture.

#### Resolution:

- Updated the API call to fetch user information properly.
- Final function:

```javascript
async function getUserInfo(token) {
    // Code for fetching user info
}
```

#### Error: Objects are not valid as a React child (found: object with keys {error}).

- **Description**: This error occurred when trying to render an object directly as a child component in React, which is not allowed.
- **Expected Behavior**: Objects should not be rendered directly as React children.
- **Actual Behavior**: The error occurred due to attempting to render an object directly as a React child.

#### Resolution:

- Updated the code to render the specific property of the object instead of the object itself.
- Final code snippet:

```javascript
<Text style={[styles.name]}>
    {userInfo ? userInfo.display_name : 'Unknown User'}
</Text>
```

#### Error: TypeError: Cannot read property 'map' of undefined

- **Description**: This error occurred when trying to access the `map` method of an undefined property.
- **Expected Behavior**: The property should be defined and accessible.
- **Actual Behavior**: The error occurred due to trying to access the `map` method of an undefined property.

#### Resolution:

- Corrected the API call to ensure that the property is defined.
- Final function:

```javascript
async function getTopTracks(token) {
    // Code for fetching top tracks
}
```

#### Warning: Each child in a list should have a unique "key" prop.

- **Description**: This warning indicates that each item in a list should have a unique "key" prop to optimize React's rendering performance.
- **Expected Behavior**: Each item in the list should have a unique "key" prop.
- **Actual Behavior**: The warning appeared due to duplicate "key" props in the list items.

#### Resolution:

- Updated the key generation logic to ensure uniqueness for each item.
- Final key extraction code:

```javascript
keyExtractor={(item, index) => `recent_${item.track.album.id}_${index}`}
```

These resolutions address the reported issues and ensure proper functionality of the application. If further assistance is needed, feel free to ask.






#### Error: 
 ERROR  Error fetching current track: JSON Parse error: Unexpected end of input
 ERROR  Error fetching current track: [SyntaxError: JSON Parse error: Unexpected end of input]

- **Description**: This occurred when trying to pull from the spotify api without the correct permission or incorrect URI.
- **Steps to Reproduce**:
  - remove list of permission or mistype the uri
- **Expected Behavior**: return json that is formatted correctly for pulling spotify data
- **Actual Behavior**: empty json or null

#### Resolution:

-implemented section for requesting the right permissions for token + fixed uri
- Final function:

```
    const [request, response, promptAsync] = useAuthRequest(
        {
            clientId: 'e1316c7324f34e9baad599caa68aadd2', // Parham's Client
            //clientId: 'df72319c2a67411985723932d7d0ac4b', // Kevin's Client:
            scopes: [
                'user-read-email',
                'user-read-private',
                'playlist-modify-public',
                'user-read-currently-playing',
                'user-read-recently-played',
                'playlist-read-private',
                'user-library-read',
                'user-modify-playback-state',
                'user-top-read',
                'user-follow-read'
            ],
            usePKCE: false,
            redirectUri: makeRedirectUri({ scheme: 'nostalgify', native: "exp://localhost:8081", native: "http://localhost:8081"}),
        },
        discovery
    );

```

