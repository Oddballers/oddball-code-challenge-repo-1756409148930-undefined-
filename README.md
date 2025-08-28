# oddball-code-challenge-repo-1756409148930-undefined-

```markdown
# Coding Challenge

## Problem Description
You are tasked with building a simplified form handling service that allows users to create, validate, and submit forms dynamically. The service should be structured using React for the frontend and Ruby on Rails for the backend. You will implement reusable React components that can manage schema-based forms, handle data validation, and develop APIs for form submission workflows.

Your goal is to create a minimal working application that adheres to the specifications outlined below. 

## Requirements
1. **Frontend (React)**
   - Create a reusable form component that can dynamically render fields based on a JSON schema.
   - Implement data validation for the fields based on the given schema.
   - Use the VA Design System for styling the components.
   - Implement error handling to display validation messages.
   - Ensure the form is accessible and meets WCAG standards.

2. **Backend (Ruby on Rails)**
   - Create a RESTful API that supports form submissions.
   - Implement validation logic for incoming data on the server-side.
   - Ensure the API is secure and follows best practices for REST.

3. **Documentation**
   - Include a README file that explains how to set up and run the application.
   - Document the API endpoints, expected input, and output.

## Technical Specifications
- **Frontend:** 
  - React (use `create-react-app` to bootstrap your application).
  - Use `axios` for making API requests.
  
- **Backend:** 
  - Ruby on Rails (version 6.x or later).
  - Use PostgreSQL as the database.

- **Testing:** 
  - Include unit tests for the React components and API endpoints.
  
## Evaluation Criteria
- **Functionality:** The application meets all specified requirements and works as intended.
- **Code Quality:** Code is clean, well-structured, and follows best practices.
- **Accessibility:** The form adheres to accessibility guidelines.
- **Documentation:** README and API documentation are clear and complete.
- **Testing:** Adequate tests are provided for both front-end and back-end.

## Submission Instructions
1. Fork the provided repository link (to be shared with candidates).
2. Implement the requirements outlined above.
3. Ensure your code is pushed to a public GitHub repository.
4. Submit the link to your repository along with any additional documentation you find relevant for this challenge.

## Starter Code Files

### 1. Frontend Starter Code (`src/components/Form.js`)
```javascript
import React, { useState } from 'react';
import axios from 'axios';

const Form = ({ schema }) => {
    const [formData, setFormData] = useState({});
    const [errors, setErrors] = useState({});

    const handleChange = (e) => {
        const { name, value } = e.target;
        setFormData({ ...formData, [name]: value });
    };

    const validateForm = () => {
        let validationErrors = {};
        // Validation logic based on schema
        schema.fields.forEach(field => {
            if (field.required && !formData[field.name]) {
                validationErrors[field.name] = `${field.label} is required`;
            }
        });
        return validationErrors;
    };

    const handleSubmit = async (e) => {
        e.preventDefault();
        const formErrors = validateForm();
        if (Object.keys(formErrors).length > 0) {
            setErrors(formErrors);
            return;
        }
        try {
            const response = await axios.post('/api/forms', formData);
            // Handle success
        } catch (error) {
            // Handle error
        }
    };

    return (
        <form onSubmit={handleSubmit}>
            {schema.fields.map((field) => (
                <div key={field.name}>
                    <label>{field.label}</label>
                    <input 
                        type={field.type} 
                        name={field.name} 
                        onChange={handleChange} 
                    />
                    {errors[field.name] && <span>{errors[field.name]}</span>}
                </div>
            ))}
            <button type="submit">Submit</button>
        </form>
    );
};

export default Form;
```

### 2. Backend Starter Code (`app/controllers/forms_controller.rb`)
```ruby
class FormsController < ApplicationController
  skip_before_action :verify_authenticity_token

  def create
    form_data = params[:form_data]
    # Validation logic here
    if validate_form(form_data)
      # Save form data to the database
      render json: { message: 'Form submitted successfully' }, status: :created
    else
      render json: { error: 'Validation failed' }, status: :unprocessable_entity
    end
  end

  private

  def validate_form(form_data)
    # Implement your validation logic here
    # Return true if valid, false otherwise
  end
end
```

### 3. JSON Schema Example (`schema.json`)
```json
{
  "fields": [
    {
      "name": "firstName",
      "label": "First Name",
      "type": "text",
      "required": true
    },
    {
      "name": "lastName",
      "label": "Last Name",
      "type": "text",
      "required": true
    },
    {
      "name": "email",
      "label": "Email",
      "type": "email",
      "required": true
    }
  ]
}
```

### Known Bugs
- The form component does not correctly handle the submission response from the API. It should provide user feedback on success or error states.
- The validation logic in the backend does not return specific validation error messages yet.
- Accessibility features such as ARIA roles and error handling messages may be incomplete.

Good luck with your coding challenge! We look forward to seeing your solutions.
```