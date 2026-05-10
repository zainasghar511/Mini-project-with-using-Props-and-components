
---

# 🚀 Freelancer Directory: Component-Based Architecture

A professional-grade repository demonstrating advanced **Frontend Development** principles. This project showcases a structured data-driven approach to building modern web interfaces using **JavaScript (ES6+)** and **React** concepts.

## 📁 Technical Highlights

### 1. Modular Data Management (Export/Import)

The core dataset is decoupled from the UI logic to follow the **Single Responsibility Principle**. By utilizing **ES6 Modules**, the data is exported from a central file and imported where needed, ensuring a clean and maintainable codebase.

```javascript
// Data handling via ES6 Modules
export default userProfiles; 

```

### 2. Props & Component Reusability

This dataset is specifically architected to be consumed as **Props**. It allows for the creation of a single, highly reusable `<ProfileCard />` component that can render any user's data dynamically.

* **Dynamic Mapping:** Uses the `.map()` method to transform raw data into UI elements.
* **Prop Drilling Prevention:** Designed for clean data flow from parent to child components.

### 3. Advanced Data Schema

Each profile object includes properties optimized for specific UI/UX features:

* **Availability Logic:** A `boolean` flag (`isAvailable`) for real-time status indicators.
* **Experience Bio:** A human-readable string: *"[Name] is a [Title] who worked at [Company] for [X] years."*
* **Multi-Tag System:** Skills are categorized into `tag1`, `tag2`, and `tag3` for granular CSS styling, plus an `extraTags` counter for UI overflow.

---

## 🛠️ Data Structure Overview

| Property | Type | Usage |
| --- | --- | --- |
| `id` | Number | Unique key for React list rendering. |
| `fullName` | String | User's display name. |
| `experience` | String | Formatted professional background sentence. |
| `isAvailable` | Boolean | Conditional rendering for "Open to Work" status. |
| `tag1 / tag2 / tag3` | String | Individual skill badges for UI layout. |
| `extraTags` | String | Overflow indicator (e.g., +5) for additional skills. |

---

## 🚀 Implementation Example (React)

```jsx
// Importing the data
import userProfiles from './data/userProfiles';

// Passing data as Props to a Component
const ProfileList = () => {
  return (
    <div className="profile-grid">
      {userProfiles.map((profile) => (
        <ProfileCard key={profile.id} data={profile} />
      ))}
    </div>
  );
};

```

## 🎯 Project Goals

* Demonstrate mastery of **JavaScript Objects and Arrays**.
* Implement **Conditional Rendering** based on user availability.
* Showcase a **Clean Code** architecture using modular exports.

---

### 📝 How to Use

1. Clone this repository.
2. Import `userProfiles` into your main application file.
3. Use the data to populate your UI components and practice dynamic styling.

---

**This project is a testament to scalable frontend architecture and data-driven design.**
