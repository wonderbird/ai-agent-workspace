# Template for new Projects

This folder contains template files for new projects.

## Usage

Copy the plain files over:

```shell
cd your-project
cp -Rv path/to/project-template/* .

for file in dot.*; do
  dest=$(echo $file | sed 's/dot\././')
  mv -v $file dest
done
```
