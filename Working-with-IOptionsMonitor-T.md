Example From MongoOptions.Blazor:

this examples uses IOptionsMonitor to keep you CSS files updated instantly when edited in the UI.
```razor
@using Microsoft.Extensions.Options
@using MongoOptions.Blazor.Configs
@inject IOptionsMonitor<MongoThemeOptions> ThemeMonitor
@implements IDisposable

<style>
    :root {
        --theme-primary: @CurrentTheme.PrimaryColor;
        --theme-displayname-color: @CurrentTheme.DisplayNameColor;
        --theme-displayname-size: @CurrentTheme.DisplayNameSize;
        --theme-typename-color: @CurrentTheme.TypeNameColor;
        --theme-typename-size: @CurrentTheme.TypeNameSize;
        --theme-bordercolor-primary: @CurrentTheme.BorderColorPrimary;
        --theme-bordercolor-secondary: @CurrentTheme.BorderColorSecondary;
    }
</style>

@code {
    private MongoThemeOptions CurrentTheme => ThemeMonitor.CurrentValue;
    private IDisposable? _onChangeToken;

    protected override void OnInitialized()
    {
       _onChangeToken = ThemeMonitor.OnChange(_ => InvokeAsync(StateHasChanged));
    }

    public void Dispose() => _onChangeToken?.Dispose();
}
```

Because we cleared the cache with .RunMongoOptions() we don't need to do anything else beside add the onChange handler.
As soon as this configuration is updated in the database, your css values will be update immediately to reflect
the changes.

If you wanted too, you could change ThemeMonitor.CurrentValue to ThemeMonitor.Get("ThemeName") to have multiple configurations ready to go.

Under the Hood:

When you save a change via the UI, the library updates MongoDB and refreshes the internal cache. This automatically triggers the IOptionsMonitor.OnChange event, which tells our CSS component to re-render with the new colors.