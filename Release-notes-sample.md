![Screen](https://hubstream-my.sharepoint.com/:i:/g/personal/anathanaeljoseph_hubstream_net/EYa-ILu5A4hGqtrLLCH54qsBAhVqRsYUUpsVLeBemOOzaA?e=g95tQi)# Release Notes: Product Version 2.3.0

**Release Date**: September 11, 2024  
**Version**: 2.3.0  
**Previous Version**: 2.2.1

---

## New Features

### 1. **User Role Management System**
   - Introduced a user role management system that allows administrators to assign roles and permissions.
   - **Key highlights**:
     - Admins can now create custom roles.
     - Predefined roles include: Admin, Editor, Viewer.
     - Role-based access control for different sections of the product.
     - **API Integration**: The new `GET /roles` and `POST /roles` endpoints allow for role management via API.
     - **UI Changes**: A dedicated tab for role management has been added in the Settings menu.

   **Documentation**: [Role Management Guide](https://example.com/docs/role-management)

### 2. **Advanced Search Filters**
   - Implemented advanced search capabilities with the following filters:
     - **Date Range**: Search by custom date ranges.
     - **Tags**: Filter by multiple tags simultaneously.
     - **User Activity**: Search based on user activity levels over a specified period.
   - **How to use**: Users can access these filters in the search panel under the "Advanced" tab.
   - **UI Enhancements**: Updated search UI for a more streamlined user experience.

   **Documentation**: [Advanced Search Filters](https://example.com/docs/advanced-search)

##  Improvements

### 1. **Performance Enhancements**
   - **Query Optimization**: Reduced response time for large datasets by optimizing database queries.
   - **Reduced Latency**: Improved page load times by 15% on average through better caching and resource loading.
   - **Memory Management**: Lowered memory consumption during heavy API calls.

### 2. **UI/UX Enhancements**
   - **Improved Dashboard Layout**:
     - Redesigned the main dashboard for better data visibility and accessibility.
     - Added collapsible sections for detailed reports.
   - **Responsive Design**:
     - Enhanced mobile responsiveness across all devices.
     - New adaptive layouts for tablets and smaller screens.
   - **Color Contrast Improvements**:
     - Updated color schemes to comply with WCAG 2.1 standards for accessibility.

##  Bug Fixes

### 1. **Issue with Notification Delivery**
   - Fixed an issue where email notifications were not being sent for some user-triggered actions.
   - **Details**:
     - The issue was caused by incorrect SMTP server configurations in certain environments.
     - A fallback mechanism has been added to handle SMTP connection failures.

### 2. **Error on File Uploads**
   - Fixed a bug that prevented users from uploading files larger than 5MB.
   - The file size limit has been increased to 50MB with clear error messages if exceeded.

### 3. **Broken Links in the Documentation**
   - Corrected broken links in the API documentation.
   - All URLs in the developer section have been verified and updated.

### 4. **Incorrect Time Zone Handling**
   - Resolved issues with incorrect time zone conversion in calendar events for users outside the UTC timezone.
   - The system now auto-detects the user's time zone and adjusts event times accordingly.

---

##  Known Issues

### 1. **Inconsistent Exporting of Reports**
   - Exported reports may display incorrect formatting in certain spreadsheet applications.
   - **Workaround**: Open the exported file in Google Sheets for correct formatting.

### 2. **Slow Loading on Older Devices**
   - Users with older mobile devices (e.g., iPhone 6 or older) may experience slow loading times on the dashboard.

##  Deprecations

### 1. **Deprecated Endpoints**
   - The following API endpoints will be deprecated in version 3.0.0:
     - `GET /users/list`
     - `POST /files/upload`
   - Please update your integrations to use the new `/v2/users` and `/v2/files` endpoints.

##  Documentation Updates
   - The user manual has been updated to reflect the new role management and search features.
   - Added a new section on integrating our product with third-party applications via webhooks.

   **Read the full updated documentation**: [Product Documentation](https://example.com/docs)

##  Development Resources
   - **SDK Update**: Our SDKs have been updated to support the new API endpoints.
   - **New GitHub Repository**: The codebase for custom widgets is now available for open-source contribution.
   
   **GitHub Link**: [GitHub Repository](https://github.com/example/project)

##  Thank You
We would like to extend our gratitude to all users who provided feedback and helped us improve the product. Your input is invaluable!

If you encounter any issues or have suggestions, please contact our support team: [support@example.com](mailto:support@example.com)