# Downloads one experiment folder from github.com/Peasac/dl-lab
$n = Read-Host "Experiment (e.g. 9, 2a)"
$e = "exp$n"
$ProgressPreference = 'SilentlyContinue'
New-Item -ItemType Directory -Force -Path $e | Out-Null
$files = Invoke-RestMethod "https://api.github.com/repos/Peasac/dl-lab/contents/$e"
foreach ($f in $files) {
    Write-Host "Downloading $($f.name)..."
    Invoke-WebRequest $f.download_url -OutFile "$e\$($f.name)"
}
Write-Host "Done. Files are in the '$e' folder."
