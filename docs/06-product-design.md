# Product Design

## 1. User Flows

The user flows show the main actions and decisions in the mobile, desktop and admin interfaces.

[View all user flows in FigJam](https://www.figma.com/board/GHKq80R821dCy4xiUrwzb7/CDMX-Bin-Map-%E2%80%93-UX-Research?node-id=0-1&p=f&t=tnksvmd7ttVTCvzS-0)

<a id="uf-01"></a>
### UF-01. User – Find a trash bin and get directions

```mermaid
flowchart TD
    A(Open map) --> B{Location access granted?}
    B -->|Yes| C(Show current location, bins and highlight the nearest accessible bin)
    B -->|No| D(Show bins on the map)
    C --> E(Select a bin)
    D --> E
    E --> F(View bin details)
    F --> G{Available and currently accessible?}
    G -->|Yes| H(Get walking directions)
    H --> I(View route, distance and walking time)
    G -->|No| J(Show unavailable state and suggest another bin)
```

<a id="uf-02"></a>
### UF-02. User – Filter trash bins

```mermaid
flowchart TD
    A(Open map) --> B(Open filters)
    B --> C(Select filters, including Available now)
    C --> D(Apply filters)
    D --> E{Matching visible bins found?}
    E -->|Yes| F(Show matching bins)
    E -->|No| G(Show empty state)
    G --> H(Change or reset filters)
    H --> C
```

<a id="uf-03"></a>
### UF-03. User – Sign in and sign out

```mermaid
flowchart TD
    A(Select Sign in) --> B(Continue with Google)
    B --> C{Authentication successful?}
    C -->|Yes| D{Existing account?}
    C -->|No| E(Show error and retry)
    E --> B
    D -->|Yes| F(Sign in)
    D -->|No| G(Create account)
    G --> F
    F --> H(Return to previous screen)
    H --> I(Sign out)
    I --> J(Continue as guest)
```

<a id="uf-04"></a>
### UF-04. User – Add a new trash bin

```mermaid
flowchart TD
    A(Select Add bin) --> B{Signed in?}
    B -->|Yes| C(Select location on map)
    B -->|No| D(Sign in with Google)
    D --> C
    C --> E(Enter bin details)
    E --> F{Indoor location?}
    F -->|Yes| G(Enter opening hours)
    F -->|No| H(Check for duplicates)
    G --> H
    H --> I{Duplicate found?}
    I -->|No| J(Submit for review)
    I -->|Yes| K(Show existing bin)
    J --> L(Show confirmation)
```

<a id="uf-05"></a>
### UF-05. User – Suggest changes to a trash bin

```mermaid
flowchart TD
    A(Select bin) --> B(View bin details)
    B --> C(Select Suggest changes)
    C --> D{Signed in?}
    D -->|Yes| E(Edit bin details)
    D -->|No| F(Sign in with Google)
    F --> E
    E --> G(Submit changes for review)
    G --> H(Show confirmation)
```

<a id="uf-06"></a>
### UF-06. User – Report a problem

```mermaid
flowchart TD
    A(Select bin) --> B(View bin details)
    B --> C(Select Report a problem)
    C --> D{Signed in?}
    D -->|Yes| E(Select reason)
    D -->|No| F(Sign in with Google)
    F --> E
    E --> G(Missing)
    E --> H(Damaged)
    E --> I(Overflowing)
    G --> J(Submit report)
    H --> J
    I --> J
    J --> K(Show confirmation)
```

<a id="uf-07"></a>
### UF-07. Admin – Review and moderate submissions

```mermaid
flowchart TD
    A(Sign in) --> B{Admin role?}
    B -->|Yes| C(Open moderation queue)
    B -->|No| D(Access denied)
    C --> E(Select pending submission)
    E --> F(Review submission details)
    F --> G{Approve?}
    G -->|Yes| H{Submission type?}
    G -->|No| I(Reject submission)
    H -->|New bin| J(Publish bin)
    H -->|Correction| K(Update bin details)
    H -->|Missing report| L(Hide bin until manually restored)
    H -->|Damaged report| M(Mark unavailable until manually restored)
    H -->|Overflowing report| O(Mark unavailable for 24 hours from approval)
    J --> N(View submissions of any status)
    K --> N
    L --> N
    M --> N
    O --> N
    I --> N
```

<a id="uf-08"></a>
### UF-08. Admin – Add a trash bin

```mermaid
flowchart TD
    A(Sign in) --> B(Open Bin Management)
    B --> C(Select Add bin)
    C --> D(Select location and enter bin details)
    D --> E{Indoor location?}
    E -->|Yes| F(Enter opening hours)
    E -->|No| G(Check for duplicates)
    F --> G
    G --> H{Duplicate found?}
    H -->|Yes| I(Review existing bin)
    H -->|No| J(Save bin as Available)
    J --> K(Show bin in management table and public map)
```

<a id="uf-09"></a>
### UF-09. Admin – Edit a trash bin

```mermaid
flowchart TD
    A(Sign in) --> B(Open Bin Management)
    B --> C(Search or filter bins, including Hidden)
    C --> D(Select bin and view details)
    D --> E(Edit bin details or availability)
    E --> F(Save changes directly)
    F --> G(Show updated bin)
```

## 2. Wireframes

The wireframes show the layout and main controls of the mobile, desktop and admin interfaces.

[View all wireframes in Figma](https://www.figma.com/design/PbDUhDYsifFURtOWNeIkIO/CDMX-Bin-Map-%E2%80%93-Product-Design?node-id=2-320&t=QLzhnXyUNnH809gG-0)

### 2.1. User – Mobile

- Map and Navigation – [UF-01](#uf-01), [UF-02](#uf-02)
- Authentication and Account – [UF-03](#uf-03)
- Community Contributions – [UF-04](#uf-04), [UF-05](#uf-05), [UF-06](#uf-06)

### 2.2. User – Desktop

- Map and Navigation – [UF-01](#uf-01), [UF-02](#uf-02)
- Authentication and Account – [UF-03](#uf-03)
- Community Contributions – [UF-04](#uf-04), [UF-05](#uf-05), [UF-06](#uf-06)

### 2.3. Admin – Desktop

- Authentication – [UF-03](#uf-03)
- Submission Management – [UF-07](#uf-07)
- Bin Management – [UF-08](#uf-08), [UF-09](#uf-09)

## 3. Visual Design

The visual designs show the layout and appearance of the mobile, desktop and admin interfaces.

[View visual designs in Figma](https://www.figma.com/design/PbDUhDYsifFURtOWNeIkIO/CDMX-Bin-Map-%E2%80%93-Product-Design?node-id=1-2)

### 3.1. Design System

![Design System](./assets/visual-design/design-system.png)

### 3.2. User – Mobile

- Map and Navigation – [UF-01](#uf-01), [UF-02](#uf-02)

![Map and Navigation](./assets/visual-design/user-mobile-map-and-navigation.png)

- Authentication and Account – [UF-03](#uf-03)

![Authentication and Account](./assets/visual-design/user-mobile-authentication-and-account.png)

- Community Contributions – [UF-04](#uf-04), [UF-05](#uf-05), [UF-06](#uf-06)

![Community Contributions](./assets/visual-design/user-mobile-community-contributions.png)

### 3.3. User – Desktop

- Map and Navigation – [UF-01](#uf-01), [UF-02](#uf-02)

![Map and Navigation](./assets/visual-design/user-desktop-map-and-navigation.png)

- Authentication and Account – [UF-03](#uf-03)

![Authentication and Account](./assets/visual-design/user-desktop-authentication-and-account.png)

- Community Contributions – [UF-04](#uf-04), [UF-05](#uf-05), [UF-06](#uf-06)

![Community Contributions](./assets/visual-design/user-desktop-community-contributions.png)

### 3.4. Admin – Desktop

- Authentication – [UF-03](#uf-03)

![Authentication](./assets/visual-design/admin-authentication.png)

- Submission Management – [UF-07](#uf-07)

![Submission Management](./assets/visual-design/admin-submission-management.png)

- Bin Management – [UF-08](#uf-08), [UF-09](#uf-09)

