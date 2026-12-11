# Rental driver check in Windows .NET

Matches the driver at handover to the booking photo. This is the Windows .NET version, written in C#.

Quick selfie at the desk, one match call, and the keys get released or held.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## Getting it running

1. Start the recognition service on port 8092.
2. Point `Reference:ImagePath` at a reference photo in `appsettings.json`, or set `Reference__ImagePath`.
3. Run `dotnet run` and open the URL it prints.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Things to know

Keep the engine files next to the built executable, or the service can't find them.

Thanks for reading. Pull requests with small fixes are fine.
