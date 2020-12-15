### Get metadata
`exiftool *.jpg`

### Get hidden data
`steghide extract -sf *.jpg`

### Identifying files and code embedded
`binwalk -h` binwalk might need additional dependency http://www.infotinks.com/binwalk-tutorial/

### Not intuitive, albeit it exists
`strings`