### Get metadata
`exiftool *.jpg`

### Get hidden data
`steghide extract -sf *.jpg`

### Identifying files and code embedded
`binwalk -h`

### Not intuitive, albeit it exists
`strings`