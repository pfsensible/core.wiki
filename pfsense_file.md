```
> PFSENSE_FILE    (/home/fbor/ansible/lib/ansible/modules/network/pfsense/pfsense_file.py)

  Manage pfSense files

  * This module is maintained by The Ansible Community
OPTIONS (= is mandatory):

- content
  file content, base64 encoded
  [Default: (null)]
  type: str

= name
  filename

  type: str

- permissions
  file permissions, in 4 octal format
  [Default: (null)]
  type: str

- state
  State in which to leave the file
  (Choices: present, absent)[Default: present]
  type: str


AUTHOR: Frederic Bor (@f-bor)
  METADATA:
    status:
    - preview
    supported_by: community
  

EXAMPLES:

- name: Add a text file
  pfsense_file:
    name: /root/remote_file
    content: "{{ lookup('file', './localfile') | b64encode }}"
    permissions: "0600"
    state: present

- name: Remove file
  pfsense_gateway:
    name: /root/remote_file
    state: absent

- name: Load binary file into variable
  local_action:
    module: slurp
    src: "./binary_file"
  register: bin_file

- name: Push binary file to remote
  pfsense_file:
    name: /root/remote_file
    content: "{{ bin_file.content }}"
    permissions: "0700"
    state: present


RETURN VALUES:

commands:
    description: the set of commands that would be pushed to the remote device (if pfSense had a CLI)
    returned: always
    type: list
    sample: ["create /root/remote_file", "set /root/remote_file permissions from 0644 to 0600", "delete /root/remote_file"]
```
