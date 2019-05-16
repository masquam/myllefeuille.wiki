myllefeuille is tiny knowledge management system with wiki-like markup.

Knowledges are displayed without login.
The user authority:
* knowledge create/edit only 
* administrator: knowledge plus user create/edit

### setup
1. Install node.js, mongodb (and git）
1. Create a directory, and execute  **git clone git://github.com/masquam/myllefeuille.git**
1. On myllefeuille directory, execute  **npm install**
1. To use HTTPS, prepare the certificate and key.
1. In config directory, copy config.js.sample to config.js, and edit as nesessary.
1. In tools directory, execute  **node ./createuser.js** , which create a new user(testuser).
1. In myllefeuille directory, execute  **npm start**