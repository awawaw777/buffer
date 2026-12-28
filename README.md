using var dialog = new OpenFileDialog
{
    Title = "Выберите базу данных Access",
    Filter = "База Access (*.accdb)|*.accdb"
};

if (dialog.ShowDialog() != DialogResult.OK)
    return;

var store = new DataStore(dialog.FileName);
